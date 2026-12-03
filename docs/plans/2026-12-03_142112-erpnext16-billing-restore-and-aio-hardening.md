# ERPNext16 账单页恢复与 AIO 构建加固 实施计划

> **For Hermes:** 执行时使用 `subagent-driven-development` 技能逐任务派发；每个任务完成后做 spec 合规 + 代码质量双阶段审查。

**Goal:** 先用最低风险手段把「祺富账单 / 吉众账单」等 11 月代码恢复到生产容器（方案 A），再把 `ashanzzz/docker` 的 ERPNext16 AIO 构建改造成"可复现、可验证、重建不丢代码"的形态，最终把生产容器切到正确镜像并关闭"旧镜像静默重建"的复发路径。

**Architecture:**
- 应用代码唯一真源：`ashanzzz/erpnext16-ashan`（本机 `/opt/data/repos/erpnext16-ashan`，`main@0682e7e0`）。
- 镜像唯一构建入口：`ashanzzz/docker` 的 `.github/workflows/erpnext16-single-container-aio.yml`，通过 `scripts/fetch-ashan-custom-app.sh` 在构建期把 app 快照 vendored 进 `custom-apps/ashan_cn_procurement`。
- 运行时：容器 `erpnext16`（`6888 -> 8080`），仅 `sites/` 为 bind mount，app 代码位于镜像层；`entrypoint.sh` 每次启动都会执行 `refresh_image_assets` + `bench --site site1.local migrate`，因此"镜像里的代码"决定 Page/DocType 元数据的存在与否。
- 本次事故链：CA 自动更新 → 容器按本地旧镜像 `cbea186`（v16.37.0 / app `737fbc4d` / 2026-10-01）重建 → 启动 migrate 按旧代码清理孤儿 Page/DocType → 11-12 之后新增的账单页消失。

**Tech Stack:** Frappe/ERPNext 16 (frappe 16.36.1 / erpnext 16.37.0)、`bench` 5.31.0、Node v24.21.0（`/home/frappe/.nvm/current/bin`）、Docker/Unraid dockerMan、GitHub Actions + GHCR、外部 MariaDB `192.168.8.11:3306/erpnext16`、外部 Redis `192.168.8.11:6379`。

---

## 当前状态 vs 目标状态

**当前状态（2026-12-03 14:00 实测）**

| 项目 | 现状 |
|---|---|
| 容器镜像 | `sha256:cbea186…`（`v16.37.0-external-aio`，构建于 2026-10-01） |
| 容器内 app commit | `737fbc4d`（2026-10-01），app 版本 `0.12.1` |
| 仓库 main | `0682e7e0`，与 `origin/main` 一致，工作区干净 |
| 缺失文件 | 99 个（4 个 Page、7 个 DocType、services、patches、business_center、api、print_engine、public、tests） |
| 缺失 Page | `qifu-billing-workbench`（祺富账单）、`jizhong-billing-workbench`（吉众账单）、`procurement-flow-overview`、`print-template-studio` |
| 缺失 DocType 记录 | `Ashan Doc Map`、`Ashan Doc Map Log`、`Ashan Print Template`、`Ashan Print Template Version`、`Ashan Recurring Expense Config`、`Jizhong Employee Type Policy`、`Reimbursement Payee` |
| 数据表 | 全部健在（Doc Map 352 / Log 392 / Recurring 6 / Template 5+5 / JZ Policy 5 / Payee 1 / PI 160 / PE 97 / RR 62） |
| Patch Log | 15 条已执行，含 `v2_3.mark_line_remark_required`（2026-12-02 22:27），热推后 migrate **不会重跑** |
| GHCR `latest` | `sha256:0e440e33…`（12-02 构建，erpnext v16.61.0） |
| 本机镜像 | `7ba99414…`（= `cbea186`，10-01）→ 新镜像未拉取成功 |
| 自动更新 | `/boot/config/plugins/ca.update.applications/docker_update.cron` = `0 2 * * *`，`erpnext16` 在更新名单 |

**目标状态**

1. 生产容器恢复 4 个 Page、7 个 DocType，账单页可打开且数据完整。
2. AIO 构建**锁定 app commit**，构建产物可自证（镜像内 `.ashan-source-commit` + 页面文件断言）。
3. 部署走"按 digest 拉取 → 校验 → 备份 → 重建 → 健康检查 → 页面断言"的脚本，不再依赖 CA 自动更新。
4. `erpnext16` 退出 CA 自动更新名单，Unraid 模板改用不可变 tag。
5. 代码漂移可监控（容器 commit ≠ 仓库 main 时告警）。

---

## 硬约束与已定决策

1. **不做兼容层**：缺失即恢复，不保留旧版页面/旧 Doctype 的兼容分支。
2. **生产写操作前必须备份**：`bench --site site1.local backup --with-files`，备份落 `sites/.../private/backups`（bind mount，容器重建不丢）。
3. **凭据不出现在脚本/文档**：部署脚本从 `docker inspect` 继承环境变量，不硬编码密码。
4. **Phase 4 先保持 ERPNext 大版本不变**：新镜像按 `v16.37.0` 重建（只换 app 代码），避免 16.37 → 16.61 的 schema 升级与本次恢复混在一起。升级另开计划。
5. **回滚锚点**：旧镜像 `cbea186`、旧 app 快照、DB 备份三者必须同时存在才允许执行 Phase 4。

---

## 风险表

| 风险 | 影响 | 缓解 |
|---|---|---|
| 热推后容器被"重建"（非重启） | 代码再次丢失 | Phase 1 完成后立即执行 Phase 3/4；Phase 5 关闭自动更新 |
| `bench migrate` 触发未执行 patch | 写库变更 | 已确认 15 条 patch 全在 `tabPatch Log`，不会重跑；仍在 T1 做全量备份 |
| app main 与 erpnext 16.37.0 不兼容 | 页面报错 | 该组合在 12-02 22:27 前实际运行过（`v2_3` patch 即当时执行），属已验证组合 |
| `bench build` 找不到 node | 资产构建失败 | 显式 `export PATH=/home/frappe/.nvm/current/bin:$PATH` |
| 重建容器丢失环境变量 | 站点连不上 DB/Redis | 部署脚本从 `docker inspect` 提取 env，不手写 |
| 新镜像拉取慢（2.9GB） | 部署窗口拉长 | 先 `docker pull` 单独执行并计时，失败则终止，不进入重建 |

---

# Phase 0 — 备份与回滚锚点

### Task 0.1: 数据库 + 附件全量备份

**Objective:** 在任何写操作前拿到可回滚的 DB 与文件备份。

**Files:** 无（产物在 `/mnt/cache/appdata/erpnext16/sites/site1.local/private/backups/`）

**Step 1: 执行备份**

```bash
docker exec erpnext16 su - frappe -c "cd /home/frappe/frappe-bench && bench --site site1.local backup --with-files"
```

**Step 2: 确认产物**

```bash
ls -la --time-style=long-iso /mnt/cache/appdata/erpnext16/sites/site1.local/private/backups | tail -5
```

Expected: 新增 `YYYYMMDD_HHMMSS-site1_local-database.sql.gz`（约 8–10MB）、`-files.tar`、`-private-files.tar`、`-site_config_backup.json` 四个文件，时间戳为当前时间。

**Step 3: 记录备份基线**

把文件名写入 `/mnt/cache/appdata/erpnext16/deploy-backups/BACKUP_BASELINE.txt`。

### Task 0.2: 固化容器运行时快照

**Objective:** 保存重建容器所需的完整配置，供 Phase 4 复用与回滚。

**Step 1: 创建备份目录并导出 inspect**

```bash
mkdir -p /mnt/cache/appdata/erpnext16/deploy-backups
TS=$(date +%Y%m%d-%H%M%S)
docker inspect erpnext16 > /mnt/cache/appdata/erpnext16/deploy-backups/inspect-erpnext16-$TS.json
docker image inspect ghcr.io/ashanzzz/erpnext16:latest > /mnt/cache/appdata/erpnext16/deploy-backups/image-$TS.json
echo $TS > /mnt/cache/appdata/erpnext16/deploy-backups/LAST_SNAPSHOT
```

**Step 2: 导出当前容器 app 目录（回滚用）**

```bash
docker exec erpnext16 bash -lc 'cd /home/frappe/frappe-bench/apps && tar czf - ashan_cn_procurement' \
  > /mnt/cache/appdata/erpnext16/deploy-backups/app-737fbc4d.tgz
ls -lh /mnt/cache/appdata/erpnext16/deploy-backups/app-737fbc4d.tgz
```

Expected: 文件存在，大小 1–3MB。

**Step 3: 记录缺失清单**

```bash
docker exec erpnext16 bash -lc 'ls /home/frappe/frappe-bench/apps/ashan_cn_procurement/ashan_cn_procurement/ashan_cn_procurement/page' \
  | sort > /mnt/cache/appdata/erpnext16/deploy-backups/pages-before.txt
```

Expected: 22 行，且不含 `qifu_billing_workbench` / `jizhong_billing_workbench`。

---

# Phase 1 — 方案 A：热推恢复（目标 5–10 分钟）

### Task 1.1: 打包仓库 app 目录并流式送入容器

**Objective:** 把 `main@0682e7e0` 的 app 源码送到容器 `/tmp/app.new`。

**Files:**
- Source: `/opt/data/repos/erpnext16-ashan/ashan_cn_procurement/`
- Target: `/tmp/app.new/`（容器内临时目录）

**Step 1: 打包并传输**

在 Hermes 主机执行（`_ssh_unraid_pipe.py` 会把 stdin 原样转给 Unraid 上的命令）：

```bash
tar czf - -C /opt/data/repos/erpnext16-ashan/ashan_cn_procurement . \
| /opt/data/.venv/bin/python3 /opt/data/scripts/_ssh_unraid_pipe.py \
  'docker exec -i erpnext16 bash -lc "rm -rf /tmp/app.new && mkdir -p /tmp/app.new && tar xzf - -C /tmp/app.new && find /tmp/app.new -type f | wc -l"'
```

Expected: 输出文件数 ≥ 500（仓库 app 根含 532 个 py/js/css/json）。

**Step 2: 校验关键文件存在**

```bash
/opt/data/.venv/bin/python3 /opt/data/scripts/_ssh_unraid_pipe.py \
  'docker exec erpnext16 bash -lc "ls /tmp/app.new/ashan_cn_procurement/page | grep -E \"qifu_billing_workbench|jizhong_billing_workbench\""'
```

Expected: 两行目录名。

### Task 1.2: 备份容器内现有 app 目录

**Objective:** 保留 10-01 版代码，便于 1 分钟内回滚。

**Step 1: 复制到容器内 + 宿主机**

```bash
/opt/data/.venv/bin/python3 /opt/data/scripts/_ssh_unraid_pipe.py \
  'docker exec erpnext16 bash -lc "rm -rf /tmp/app.old && cp -a /home/frappe/frappe-bench/apps/ashan_cn_procurement /tmp/app.old && du -sh /tmp/app.old"'
```

Expected: 输出体积（约 10–30MB）。

### Task 1.3: 替换 app 目录并修正属主

**Objective:** 用新代码替换旧代码，保持 `frappe:frappe` 属主。

**Step 1: 原子替换**

```bash
/opt/data/.venv/bin/python3 /opt/data/scripts/_ssh_unraid_pipe.py \
  'docker exec erpnext16 bash -lc "set -e; A=/home/frappe/frappe-bench/apps/ashan_cn_procurement; rm -rf $A.new && mv /tmp/app.new $A.new && chown -R frappe:frappe $A.new && rm -rf $A && mv $A.new $A && cat $A/.ashan-source-commit 2>/dev/null || echo NO_MARKER"'
```

Expected: 输出 `NO_MARKER`（仓库快照不含 marker 文件；如需标记可后续写入 `0682e7e0…`）。

**Step 2: 确认关键文件就位**

```bash
/opt/data/.venv/bin/python3 /opt/data/scripts/_ssh_unraid_pipe.py \
  'docker exec erpnext16 bash -lc "ls /home/frappe/frappe-bench/apps/ashan_cn_procurement/ashan_cn_procurement/page | wc -l; grep -c . /home/frappe/frappe-bench/apps/ashan_cn_procurement/ashan_cn_procurement/patches.txt"'
```

Expected: `26`（页面数）与 `15`（patch 行数）。

### Task 1.4: 停止应用服务（缩短迁移窗口）

**Objective:** 避免 migrate 期间 gunicorn 读到半成品状态。

**Step 1: 停止 supervisor 子进程**

```bash
/opt/data/.venv/bin/python3 /opt/data/scripts/_ssh_unraid_pipe.py \
  'docker exec erpnext16 bash -lc "supervisorctl stop all || true"'
```

Expected: 各进程 `stopped`。容器本身不退出（PID 1 为 supervisord）。

### Task 1.5: 执行数据库迁移（重建 Page / DocType 元数据）

**Objective:** 让 Frappe 按新代码重新注册 4 个 Page 与 7 个 DocType，并回挂已有数据表。

**Step 1: migrate**

```bash
/opt/data/.venv/bin/python3 /opt/data/scripts/_ssh_unraid_pipe.py \
  'docker exec erpnext16 bash -lc "cd /home/frappe/frappe-bench && su - frappe -c \"cd /home/frappe/frappe-bench && bench --site site1.local migrate\" 2>&1 | tail -30"'
```

Expected: 日志出现 `Updating DocTypes for ashan_cn_procurement`、`Syncing DocTypes`、`Updating Dashboard for ...`，最后无 Traceback；已执行的 15 条 patch 不再出现。

**Step 2: 确认没有未执行 patch 报错**

```bash
/opt/data/.venv/bin/python3 /opt/data/scripts/_ssh_unraid_pipe.py \
  'docker exec erpnext16 bash -lc "cd /home/frappe/frappe-bench && grep -c . logs/migrate.log 2>/dev/null || true"'
```

### Task 1.6: 构建前端资产

**Objective:** 生成 `qifu_billing_workbench` / `jizhong_billing_workbench` 的 dist 资源，否则页面白屏。

**Step 1: bench build（显式 node PATH）**

```bash
/opt/data/.venv/bin/python3 /opt/data/scripts/_ssh_unraid_pipe.py \
  'docker exec erpnext16 bash -lc "su - frappe -c \"export PATH=/home/frappe/.nvm/current/bin:\\$PATH && cd /home/frappe/frappe-bench && bench build --app ashan_cn_procurement\" 2>&1 | tail -15"'
```

Expected: 输出 `Done building ashan_cn_procurement` 或 `Building ashan_cn_procurement...` 完成后无 error。

**Step 2: 确认产物**

```bash
/opt/data/.venv/bin/python3 /opt/data/scripts/_ssh_unraid_pipe.py \
  'docker exec erpnext16 bash -lc "ls -la /home/frappe/frappe-bench/sites/assets/ashan_cn_procurement/dist/js | grep -i billing"'
```

Expected: 出现 `qifu_billing_workbench` / `jizhong_billing_workbench` 相关 bundle（若该页面用 `page` 级 JS，则产物在 `dist/js/ashan_cn_procurement.bundle.*.js` 内，需用 `grep -l qifu_billing_workbench` 验证）。

### Task 1.7: 清缓存并恢复服务

**Step 1: clear-cache + 启动**

```bash
/opt/data/.venv/bin/python3 /opt/data/scripts/_ssh_unraid_pipe.py \
  'docker exec erpnext16 bash -lc "cd /home/frappe/frappe-bench && su - frappe -c \"cd /home/frappe/frappe-bench && bench --site site1.local clear-cache\" && supervisorctl start all"'
```

Expected: 各进程 `started`。

**Step 2: 健康检查**

```bash
curl -s -o /dev/null -w '%{http_code}\n' http://192.168.8.11:6888/api/method/ping
```

Expected: `200`。

---

# Phase 2 — 恢复验收

### Task 2.1: Page 记录恢复断言

**Objective:** 4 个 Page 在 DB 中重新存在。

**Step 1: 查询**

```bash
/opt/data/.venv/bin/python3 - <<'PY'
import sys; sys.path.insert(0, '/opt/data/projects/erpnext_sync')
import sync_engine as se
code = '''
import frappe
frappe.init(site="site1.local"); frappe.connect()
for n in ("qifu-billing-workbench","jizhong-billing-workbench","procurement-flow-overview","print-template-studio"):
    print(n, "->", frappe.db.exists("Page", n))
'''
print(se.run_remote_python("erpnext16", code)[0])
PY
```

Expected: 四行均为 Page 名称（非 `None`）。

### Task 2.2: DocType 记录与数据回挂断言

**Step 1: 查询 doctype 记录 + 行数**

```bash
/opt/data/.venv/bin/python3 - <<'PY'
import sys; sys.path.insert(0, '/opt/data/projects/erpnext_sync')
import sync_engine as se
code = '''
import frappe
frappe.init(site="site1.local"); frappe.connect()
for n in ("Ashan Doc Map","Ashan Doc Map Log","Ashan Print Template","Ashan Print Template Version",
          "Ashan Recurring Expense Config","Jizhong Employee Type Policy","Reimbursement Payee"):
    tbl = "tab" + n
    rows = frappe.db.sql("SELECT COUNT(*) FROM `%s`" % tbl)[0][0]
    print(n, "| doctype:", bool(frappe.db.exists("DocType", n)), "| rows:", rows)
'''
print(se.run_remote_python("erpnext16", code)[0])
PY
```

Expected: 7 行全部 `doctype: True`，行数依次为 352 / 392 / 5 / 5 / 6 / 5 / 1。

### Task 2.3: 页面可访问性与资产断言

**Step 1: HTTP 状态（未登录应 200 或 302 到登录页，不应 404）**

```bash
for p in qifu-billing-workbench jizhong-billing-workbench; do
  echo -n "$p: "; curl -s -o /dev/null -w '%{http_code}\n' "http://192.168.8.11:6888/app/$p"
done
```

Expected: `200` 或 `302`（登录跳转）；**不得为 404**。

**Step 2: 页面 JS 已被 doctype 元数据引用**

```bash
/opt/data/.venv/bin/python3 - <<'PY'
import sys; sys.path.insert(0, '/opt/data/projects/erpnext_sync')
import sync_engine as se
code = '''
import frappe, json
frappe.init(site="site1.local"); frappe.connect()
for n in ("qifu-billing-workbench","jizhong-billing-workbench"):
    d = frappe.get_doc("Page", n)
    print(n, "| title:", d.title, "| module:", d.module)
    print("   has api get_*_billing_data:", "get_qifu_billing_data" in (d.get("script") or "") or "get_jizhong_billing_data" in (d.get("script") or ""))
'''
print(se.run_remote_python("erpnext16", code)[0])
PY
```

Expected: 标题分别为「祺富账单」「吉众账单」，`has api ...: True`。

### Task 2.4: 业务数据抽样核对

**Objective:** 确认账单页读到的数据未受影响。

**Step 1: 抽样 PI / RR / 配置**

```bash
/opt/data/.venv/bin/python3 - <<'PY'
import sys; sys.path.insert(0, '/opt/data/projects/erpnext_sync')
import sync_engine as se
code = '''
import frappe
frappe.init(site="site1.local"); frappe.connect()
print("PI total:", frappe.db.count("Purchase Invoice"))
print("PI 11月 祺富:", frappe.db.sql("SELECT COUNT(*), ROUND(SUM(grand_total),2) FROM `tabPurchase Invoice` WHERE docstatus=1 AND company='天津祺富机械加工有限公司' AND posting_date BETWEEN '2026-11-01' AND '2026-11-30'")[0])
print("PI 11月 吉众:", frappe.db.sql("SELECT COUNT(*), ROUND(SUM(grand_total),2) FROM `tabPurchase Invoice` WHERE docstatus=1 AND company='天津吉众科技有限公司' AND posting_date BETWEEN '2026-11-01' AND '2026-11-30'")[0])
print("RR:", frappe.db.count("Reimbursement Request"), "PE:", frappe.db.count("Payment Entry"))
'''
print(se.run_remote_python("erpnext16", code)[0])
PY
```

Expected: `PI total: 160`；11 月祺富 7 张、吉众 21 张（与 12-03 事故前一致）；RR 62、PE 97。

---

# Phase 3 — AIO 构建仓库改造（`ashanzzz/docker`）

> 以下全部在 `/opt/data/workspace/ashanzzz-docker`（`main@405c756`，工作区干净）执行。

### Task 3.1: 新增 app commit 锁定文件

**Objective:** 让镜像内容可复现，不再由 `main` 漂移决定。

**Files:**
- Create: `erpnext16/ASHAN_APP_COMMIT`

**Step 1: 写入当前发布基线**

```bash
printf '%s\n' '0682e7e032c961d36c10cb02966d59a3994ae410' > /opt/data/workspace/ashanzzz-docker/erpnext16/ASHAN_APP_COMMIT
cat /opt/data/workspace/ashanzzz-docker/erpnext16/ASHAN_APP_COMMIT
```

Expected: 40 位 SHA。

### Task 3.2: 工作流支持 `ashan_ref` 输入并强制校验

**Objective:** 构建时可指定 ref；未指定时用锁定文件；解析出的 SHA 与锁定值不一致则失败。

**Files:**
- Modify: `.github/workflows/erpnext16-single-container-aio.yml`（`workflow_dispatch.inputs`、`Fetch Ashan app`、`Verify Ashan source`）

**Step 1: 增加输入项**

```yaml
      ashan_ref:
        description: "Ashan app git ref (branch/tag/SHA). Empty = erpnext16/ASHAN_APP_COMMIT."
        required: false
```

**Step 2: 改写 Fetch 步骤**

```yaml
      - name: Fetch Ashan app
        shell: bash
        env:
          ASHAN_REPO_TOKEN: ${{ secrets.ASHAN_REPO_TOKEN }}
        run: |
          set -euo pipefail
          REF="${{ github.event.inputs.ashan_ref }}"
          if [[ -z "$REF" ]]; then
            REF="$(tr -d '\r\n' < erpnext16/ASHAN_APP_COMMIT)"
          fi
          export ASHAN_REPO_REF="$REF"
          echo "Requested Ashan ref: $REF" >> "$GITHUB_STEP_SUMMARY"
          chmod +x erpnext16/scripts/fetch-ashan-custom-app.sh
          erpnext16/scripts/fetch-ashan-custom-app.sh
```

**Step 3: 改写 Verify 步骤（增加 pin 断言）**

```yaml
      - name: Verify Ashan source
        id: ashan
        shell: bash
        run: |
          set -euo pipefail
          APP="erpnext16/custom-apps/ashan_cn_procurement"
          test -f "$APP/pyproject.toml"
          test -f "$APP/ashan_cn_procurement/hooks.py"
          test -f "$APP/.ashan-source-commit"

          SHA="$(tr -d '\r\n' < "$APP/.ashan-source-commit")"
          [[ "$SHA" =~ ^[0-9a-f]{40}$ ]] || { echo "::error::Invalid Ashan commit marker: $SHA"; exit 1; }

          PIN="$(tr -d '\r\n' < erpnext16/ASHAN_APP_COMMIT 2>/dev/null || true)"
          if [[ -z "${{ github.event.inputs.ashan_ref }}" && -n "$PIN" && "$SHA" != "$PIN" ]]; then
            echo "::error::Fetched Ashan commit $SHA but pin file says $PIN"
            exit 1
          fi

          # 页面/Doctype 存在性硬断言
          test -f "$APP/ashan_cn_procurement/page/qifu_billing_workbench/qifu_billing_workbench.js"
          test -f "$APP/ashan_cn_procurement/page/jizhong_billing_workbench/jizhong_billing_workbench.js"
          test -f "$APP/ashan_cn_procurement/doctype/ashan_doc_map/ashan_doc_map.json"

          echo "sha=$SHA" >> "$GITHUB_OUTPUT"
          echo "short_sha=${SHA:0:12}" >> "$GITHUB_OUTPUT"
```

Expected（CI 日志）：`Ashan: 0682e7e0…`，断言无失败。

### Task 3.3: 发布前镜像内容自检

**Objective:** 构建成功后，在镜像内验证 app commit 与关键页面文件，防止"构建成功但代码没进镜像"。

**Files:**
- Modify: `.github/workflows/erpnext16-single-container-aio.yml`（`Pull and validate published image`）

**Step 1: 在 validate 步骤的脚本中加入**

```yaml
              test -f apps/ashan_cn_procurement/.ashan-source-commit
              test -f apps/ashan_cn_procurement/ashan_cn_procurement/page/qifu_billing_workbench/qifu_billing_workbench.js
              test -f apps/ashan_cn_procurement/ashan_cn_procurement/page/jizhong_billing_workbench/jizhong_billing_workbench.js
              test -f apps/ashan_cn_procurement/ashan_cn_procurement/doctype/ashan_recurring_expense_config/ashan_recurring_expense_config.json
              echo "Ashan commit in image: $(cat apps/ashan_cn_procurement/.ashan-source-commit)"
```

**Step 2: 断言与构建一致**

```yaml
          IMG_SHA="$(docker run --rm --entrypoint bash "$IMAGE" -lc 'cat /home/frappe/frappe-bench/apps/ashan_cn_procurement/.ashan-source-commit')"
          test "$IMG_SHA" = "${{ steps.ashan.outputs.sha }}"
```

Expected: 失败时 CI 红；成功时日志打印同一 SHA。

### Task 3.4: 构建版本与跟踪版本解耦

**Objective:** 允许临时按 `v16.37.0` 构建而不把 `ERPNEXT_VERSION` 改回旧版本。

**Files:**
- Modify: `.github/workflows/erpnext16-single-container-aio.yml`

**Step 1: 新增输入**

```yaml
      build_version:
        description: "Build against this ERPNext tag WITHOUT changing erpnext16/ERPNEXT_VERSION (e.g. v16.37.0)"
        required: false
```

**Step 2: Resolve 步骤优先使用 build_version**

```yaml
          REQUESTED="${{ github.event.inputs.build_version }}"
          [[ -z "$REQUESTED" ]] && REQUESTED="${{ github.event.inputs.version }}"
```

**Step 3: 跟踪版本只在未指定 build_version 时提交**

```yaml
      - name: Update tracked ERPNext version
        if: ${{ github.event.inputs.build_version == '' }}
```

Expected: 用 `build_version=v16.37.0` 构建后，`erpnext16/ERPNEXT_VERSION` 仍为 `v16.61.0`。

### Task 3.5: 新增部署脚本（宿主机执行）

**Objective:** 把"拉取 → 校验 → 备份 → 重建 → 健康检查 → 页面断言"固化为一条命令。

**Files:**
- Create: `erpnext16/scripts/deploy-erpnext16.sh`

**Step 1: 写入完整脚本**

```bash
#!/usr/bin/env bash
# ERPNext16 生产部署脚本（在 Unraid 宿主机执行）
# 用法: deploy-erpnext16.sh <image-ref> [expected-app-sha]
set -Eeuo pipefail

IMAGE="${1:?usage: deploy-erpnext16.sh <image-ref> [expected-app-sha]}"
EXPECTED_SHA="${2:-}"
CONTAINER=erpnext16
SITE=site1.local
BENCH=/home/frappe/frappe-bench
BACKUP_DIR=/mnt/cache/appdata/erpnext16/deploy-backups
HOST_PORT=6888
SITES_VOL=/mnt/cache/appdata/erpnext16/sites

log() { printf '[deploy] %s\n' "$*"; }
die() { printf '[deploy][ERROR] %s\n' "$*" >&2; exit 1; }

mkdir -p "$BACKUP_DIR"
TS="$(date +%Y%m%d-%H%M%S)"

# 1) 拉取镜像（失败立即终止，不进入重建）
log "pulling $IMAGE"
docker pull "$IMAGE" || die "image pull failed"

# 2) 镜像内自检
IMG_SHA="$(docker run --rm --entrypoint bash "$IMAGE" -lc "cat $BENCH/apps/ashan_cn_procurement/.ashan-source-commit")"
log "image app commit: $IMG_SHA"
if [[ -n "$EXPECTED_SHA" && "$IMG_SHA" != "$EXPECTED_SHA" ]]; then
  die "app commit mismatch: image=$IMG_SHA expected=$EXPECTED_SHA"
fi
docker run --rm --entrypoint bash "$IMAGE" -lc "
  set -e
  test -f $BENCH/apps/ashan_cn_procurement/ashan_cn_procurement/page/qifu_billing_workbench/qifu_billing_workbench.js
  test -f $BENCH/apps/ashan_cn_procurement/ashan_cn_procurement/page/jizhong_billing_workbench/jizhong_billing_workbench.js
" || die "billing pages missing in image"

# 3) 记录旧容器配置 + DB 备份
docker inspect "$CONTAINER" > "$BACKUP_DIR/inspect-$TS.json"
docker exec "$CONTAINER" su - frappe -c "cd $BENCH && bench --site $SITE backup --with-files" \
  || die "database backup failed"
log "backup done: $TS"

# 4) 提取现有环境变量（含凭据，不落盘）
mapfile -t ENVS < <(docker inspect -f '{{range .Config.Env}}{{println .}}{{end}}' "$CONTAINER" | grep -v '^PATH=' || true)
ENV_ARGS=()
for e in "${ENVS[@]}"; do ENV_ARGS+=( -e "$e" ); done

# 5) 重建
log "recreating $CONTAINER"
docker rm -f "$CONTAINER" >/dev/null
docker run -d --name "$CONTAINER" \
  --restart unless-stopped \
  --network bridge \
  -p "${HOST_PORT}:8080" \
  -v "${SITES_VOL}:/home/frappe/frappe-bench/sites" \
  "${ENV_ARGS[@]}" \
  --label net.unraid.docker.managed=dockerman \
  --label "net.unraid.docker.webui=http://[IP]:[PORT:8080]/" \
  "$IMAGE" >/dev/null

# 6) 等待健康
for i in $(seq 1 120); do
  STATUS="$(docker inspect -f '{{if .State.Health}}{{.State.Health.Status}}{{else}}{{.State.Status}}{{end}}' "$CONTAINER" 2>/dev/null || echo unknown)"
  [[ "$STATUS" == "healthy" ]] && break
  [[ "$STATUS" == "unhealthy" ]] && die "container unhealthy; check docker logs $CONTAINER"
  sleep 5
done
[[ "$STATUS" == "healthy" ]] || die "container did not become healthy in 10min"

# 7) 页面与数据断言
docker exec "$CONTAINER" bash -lc "cd $BENCH && env/bin/python -c \"
import frappe
frappe.init(site='$SITE'); frappe.connect()
pages=['qifu-billing-workbench','jizhong-billing-workbench']
for p in pages:
    assert frappe.db.exists('Page', p), p
print('pages ok')
print('PI', frappe.db.count('Purchase Invoice'))
\"" || die "post-deploy assertion failed"

log "deploy complete: $IMAGE ($IMG_SHA)"
```

**Step 2: 赋可执行权限并做语法检查**

```bash
chmod +x /opt/data/workspace/ashanzzz-docker/erpnext16/scripts/deploy-erpnext16.sh
bash -n /opt/data/workspace/ashanzzz-docker/erpnext16/scripts/deploy-erpnext16.sh
```

Expected: 无输出（语法通过）。

### Task 3.6: 文档与运行手册

**Files:**
- Create: `erpnext16/docs/deploy-runbook.md`
- Modify: `erpnext16/README.md`（在部署章节加一行指向 runbook）

**Step 1: runbook 必含小节**

1. 发布流程：改代码 → 推送 app 仓库 → 更新 `ASHAN_APP_COMMIT` → 触发 workflow → 记下镜像 digest → 执行部署脚本。
2. 回滚流程：`docker rm -f erpnext16` → 用 `BACKUP_DIR/inspect-*.json` 里的镜像 ID 重建 → 必要时 `bench --site site1.local restore <backup>`。
3. 禁止事项：不得用 `docker cp` 热推当发布；不得让 CA 自动更新接管 `erpnext16`。

### Task 3.7: 提交并触发构建

**Step 1: 提交**

```bash
cd /opt/data/workspace/ashanzzz-docker
git add erpnext16/ASHAN_APP_COMMIT erpnext16/scripts/deploy-erpnext16.sh erpnext16/docs/deploy-runbook.md erpnext16/README.md .github/workflows/erpnext16-single-container-aio.yml
git commit -m "feat(erpnext16): pin app commit, assert billing pages in image, add deploy script"
git push origin main
```

**Step 2: 触发按 v16.37.0 构建**

```bash
gh workflow run erpnext16-single-container-aio.yml \
  -f build_version=v16.37.0 \
  -f ashan_ref=0682e7e032c961d36c10cb02966d59a3994ae410 \
  -f force_rebuild=false
gh run list --workflow=erpnext16-single-container-aio.yml --limit 3
```

Expected: 新 run 状态 `in_progress`；完成后日志含 `Ashan commit in image: 0682e7e0…`。

---

# Phase 4 — 切换生产镜像

### Task 4.1: 拉取并离线校验新镜像

**Step 1: 记录 digest**

```bash
docker manifest inspect ghcr.io/ashanzzz/erpnext16:v16.37.0-aio | head -20
```

**Step 2: 拉取（单独执行，超时即中止）**

```bash
time docker pull ghcr.io/ashanzzz/erpnext16:v16.37.0-aio
```

Expected: 成功且 `docker images` 显示新 digest。

### Task 4.2: 执行部署脚本

```bash
/mnt/cache/appdata/erpnext16/deploy-backups/../../erpnext16/scripts/deploy-erpnext16.sh \
  ghcr.io/ashanzzz/erpnext16:v16.37.0-aio \
  0682e7e032c961d36c10cb02966d59a3994ae410
```

（脚本实际路径以仓库检出位置为准；若仓库不在 Unraid 上，先 `scp` 到 `/mnt/cache/appdata/erpnext16/deploy-backups/deploy-erpnext16.sh`。）

Expected: 末行 `deploy complete: ... (0682e7e0…)`，且断言打印 `pages ok`。

### Task 4.3: 生产验收

**Step 1: 版本与 commit**

```bash
docker exec erpnext16 bash -lc 'cat /home/frappe/frappe-bench/apps/ashan_cn_procurement/.ashan-source-commit; cd /home/frappe/frappe-bench && env/bin/python -c "import erpnext; print(erpnext.__version__)"'
```

Expected: `0682e7e0…` 与 `16.37.0`。

**Step 2: 账单页可打开**

浏览器访问 `http://192.168.8.11:6888/app/qifu-billing-workbench` 与 `/app/jizhong-billing-workbench`，确认：
- 标题为「祺富账单」「吉众账单」；
- 列表有数据（11 月账单可见）；
- 导出按钮可用。

**Step 3: 数据完整性抽查**

同 Task 2.4，PI 160 / RR 62 / PE 97。

### Task 4.4: 回滚演练（可选但建议）

**Objective:** 证明回滚路径可用，不做实际切换。

**Step 1: 记录回滚命令（写入 runbook）**

```bash
docker rm -f erpnext16
docker run -d --name erpnext16 --restart unless-stopped --network bridge \
  -p 6888:8080 -v /mnt/cache/appdata/erpnext16/sites:/home/frappe/frappe-bench/sites \
  <ENV_ARGS> sha256:cbea186fed437ad92f3578872b4a3252c03033d077f39d75de518fd4b5fd3b6f
```

（`<ENV_ARGS>` 从 `inspect-*.json` 还原；DB 若已迁移需 `bench restore` 对应备份。）

---

# Phase 5 — 防复发

### Task 5.1: 关闭 erpnext16 的自动更新

**Files:**
- Modify: `/boot/config/plugins/ca.update.applications/DockerUpdateSettings.json`

**Step 1: 备份并改配置**

```bash
cp /boot/config/plugins/ca.update.applications/DockerUpdateSettings.json \
   /boot/config/plugins/ca.update.applications/DockerUpdateSettings.json.bak
python3 - <<'PY'
import json
p='/boot/config/plugins/ca.update.applications/DockerUpdateSettings.json'
d=json.load(open(p))
d['containers']['erpnext16']['update']=False
json.dump(d, open(p,'w'), indent=4)
print(d['containers']['erpnext16'])
PY
```

Expected: 输出 `{'name': 'erpnext16', 'update': False}`。

### Task 5.2: Unraid 模板改用不可变 tag

**Files:**
- Modify: `/boot/config/plugins/dockerMan/templates-user/my-erpnext16.xml`

**Step 1: 改 Repository**

```bash
sed -i 's#<Repository>ghcr.io/ashanzzz/erpnext16:latest</Repository>#<Repository>ghcr.io/ashanzzz/erpnext16:v16.37.0-aio</Repository>#' \
  /boot/config/plugins/dockerMan/templates-user/my-erpnext16.xml
grep -n '<Repository>' /boot/config/plugins/dockerMan/templates-user/my-erpnext16.xml
```

Expected: 指向 `v16.37.0-aio`。

### Task 5.3: 代码漂移监控

**Objective:** 容器内 app commit 与仓库 main 不一致时告警。

**Files:**
- Create: `/opt/data/scripts/erpnext16_app_drift_check.py`（Hermes 侧）

**Step 1: 逻辑**

1. 读 `/opt/data/repos/erpnext16-ashan` 的 `git rev-parse origin/main`。
2. `docker exec erpnext16 cat .../.ashan-source-commit`。
3. 不一致 → 输出告警行；一致 → 静默（符合"定时任务默认静默"要求）。

**Step 2: 挂 cron，每日 08:30**

Expected: 正常时无输出；漂移时一条明确告警。

### Task 5.4: 发布 SOP 固化

**Step 1: 在 `AGENTS.md` 增加一节「ERPNext16 发布铁律」**

内容要点：
1. 代码只从 `ashanzzz/erpnext16-ashan` 的 commit 进镜像，禁止 `docker cp` 热推作为发布手段。
2. 每次发布必须更新 `erpnext16/ASHAN_APP_COMMIT`。
3. 部署只允许用 `deploy-erpnext16.sh`。
4. 任何容器重建前必须有当次 DB 备份。

---

## 验收标准（全部满足才算完成）

- [ ] 4 个 Page 在 DB 中存在，`/app/qifu-billing-workbench`、`/app/jizhong-billing-workbench` 打开无 404。
- [ ] 7 个 DocType 记录恢复，数据行数保持 352/392/5/5/6/5/1。
- [ ] PI 160 / RR 62 / PE 97 与事故前一致。
- [ ] CI 构建产物内含 `0682e7e0…` 且含两个账单页文件。
- [ ] 生产容器 `.ashan-source-commit` = `0682e7e0…`。
- [ ] `erpnext16` 已退出 CA 自动更新名单，模板 tag 不可变。
- [ ] 漂移监控脚本上线。

## 回滚

| 阶段 | 回滚动作 |
|---|---|
| Phase 1 后 | 用 `/tmp/app.old` 覆盖回 app 目录 → `bench migrate` → `bench build` → `supervisorctl restart all` |
| Phase 4 后（未迁移 DB） | 用 `cbea186` 镜像按 T4.4 命令重建容器 |
| Phase 4 后（DB 已迁移） | `bench --site site1.local restore <T0.1 备份>` 后再用旧镜像重建 |

## 时间预估

| 阶段 | 预计 |
|---|---|
| Phase 0 备份 | 5 分钟 |
| Phase 1 热推恢复 | 8 分钟 |
| Phase 2 验收 | 5 分钟 |
| Phase 3 仓库改造 + CI | 40 分钟（含构建） |
| Phase 4 切镜像 | 20 分钟（含 2.9GB 拉取） |
| Phase 5 防复发 | 10 分钟 |
