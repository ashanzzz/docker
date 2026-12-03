# Draft comment for unraid/webgui#2816

Target: https://github.com/unraid/webgui/issues/2816
Status: draft only — not posted.

---

Same failure on Unraid 7.4.0, with a large GHCR image — plus a false-positive "Automatically Updated" notification.

**Environment**

- Unraid 7.4.0
- CA Auto Update Applications 2026.04.14, cron `0 2 * * *`
- Container `erpnext16`, image `ghcr.io/ashanzzz/erpnext16:latest` (GHCR, public read, 5.45 GB)
- Image built by our own GitHub Actions workflow and pushed to GHCR

**Timeline (2026-12-03, all times +08:00)**

| Time | Event |
|---|---|
| 02:00:01 | `Docker Auto Update: Community Applications Docker Autoupdate running` / `Checking for available updates` |
| 02:02:13 | `Stopping erpnext16` (batch of 20 containers) |
| 02:02:49 | `Installing Updates for erpnext16 OneDrive-MultiSync ... (20 containers)` |
| 02:02:50 | container recreated (`docker inspect .Created = 2026-12-02T18:02:50Z`) |
| 02:02:56 | `Restarting erpnext16` |
| 02:03:05 | `Community Applications Docker Autoupdate finished` |
| 02:03:05 | notification sent: `erpnext16 ... Automatically Updated` |

**The new image was never pulled**

- New image on GHCR: `sha256:0e440e33...`, built `2026-12-02T15:44:51Z`, size 5.45 GB
- Image actually used by the recreated container: `sha256:cbea186...`, built `2026-10-01`, size 2.94 GB
- `docker image inspect ghcr.io/ashanzzz/erpnext16:latest` immediately after the event still resolved to the old digest `sha256:7ba99414...`
- The new image only entered the local image store at `2026-12-03 14:19:19` (mtime of `/var/lib/docker/image/overlay2/imagedb/content/sha256/<new-image-id>`), i.e. hours later, after a manual `docker pull`
- The whole 20-container batch — pull + recreate + start — took 16 seconds. 5.45 GB cannot be downloaded in that window.

Net effect: the container was recreated from the stale local `:latest` tag, silently, and reported as an update.

**Consequence (why it matters beyond a stale container)**

The container's `entrypoint.sh` runs `bench --site <site> migrate` on every start. Migrating with the older application code deleted 4 standard `Page` records and 7 standard `DocType` records that only exist in the newer code. The underlying tables and rows were untouched, but the two internal workbench pages the user depends on disappeared from the UI. A silent image rollback is therefore not cosmetic — with apps that sync schema on boot, it is data-shape destructive.

**The code path**

`emhttp/plugins/dynamix.docker.manager/include/Helpers.php` (7.4.0):

```php
$DockerClient->pullImage($image, function ($line) use (..., &$strError, ...) {
    $cnt = json_decode($line, true);
    ...
    if (isset($cnt['error'])) $strError = $cnt['error'];
    ...
});
...
if (!empty($strError)) { ... return false; }
return true;
```

Only an in-stream `error` field is treated as a failure. HTTP-level failures return a body of the form `{"message": "..."}`, which never sets `$strError`, so `pullImage()` returns `true`.

Reproduction on the same host:

```
$ curl -si --unix-socket /var/run/docker.sock -X POST \
    'http://localhost/images/create?fromImage=ghcr.io/ashanzzz/erpnext16:no-such-tag-xyz'
HTTP/1.1 404 Not Found
{"message":"manifest unknown"}
```

`DockerClient::getDockerJSON()` does parse the status line into `$code`, but nothing consumes it:

```php
if (strpos($line, 'HTTP/1') !== false) {
    $error = vsprintf('%2$s', preg_split("#\s+#", $line));
    $code  = $this::$codes[$error] ?? "Error code $error";
}
```

`CreateDocker.php` then only checks truthiness:

```php
if ($echo && !pullImage($Name, $Repository)) continue;
```

and proceeds to `docker run ... ghcr.io/ashanzzz/erpnext16:latest`, which still resolves to the local tag that was never updated.

**Why this case is slightly worse than a plain pull error**

1. The pull fails before any layer is written, so there is nothing visible in the UI.
2. The existing container is removed *before* the new one is created, so the failure is destructive by default.
3. The plugin still sends the "Automatically Updated" notification, so monitoring reports success.
4. Because old and new image IDs are equal, the "remove orphan image" branch never runs and the old image is left dangling with `RepoTags=[]`.

**Suggested fix (aligns with #2839, plus two cheap additions)**

1. In `pullImage()`, treat a non-2xx status code and/or a top-level `message` field as failure: return `false` and surface the message.
2. After a successful pull, compare the resolved local digest with the registry manifest digest and abort the recreate if they differ.
3. Do not send the "Automatically Updated" notification for containers whose image ID did not change.
4. Recreate the container only when the new image ID differs from `$oldImageID`.

Happy to test a patched build — I can reproduce this deterministically with a large GHCR image and the CA batch update.
