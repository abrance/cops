# Secrets 台账（abrance/cops）

本文是仓库运行期密钥的**元数据**台账：变量名、存放位置、长度、权限、轮换方式与验证方法。

**本文不含任何明文值**，只记长度与掩码。取值请直接到对应存放位置读。
台账基线日期：2026-11-13。

## 1. 密钥的三层结构

cops 的密钥不是「存在一处」，而是三层各存一份，职责不同：

| 层 | 位置 | 谁写入 | 谁读 | 说明 |
|---|---|---|---|---|
| L1 GitHub Actions secret | `abrance/cops` 仓库 Secrets（环境 `production`） | 人工 / `gh secret set` | `.github/workflows/deploy.yml` | 只写不读，GitHub 不回显值，因此长度只能由本机镜像或目标端反推 |
| L2 主机 secrets 文件 | cloud3（及旧云主机）`/opt/cops/secrets/<unit>.env` | Deploy 工作流「下发运行期密钥」步骤（stdin 传输，`umask 077`） | `scripts/deploy-k8s.sh` / `deploy.sh` | 每次部署按 `app.conf` 的 `SECRET_ENV` 重写，**主机上手工改会被下次部署覆盖** |
| L3 k8s Secret | cloud3 `cops` 等命名空间（由 `k8s.yaml` 的 `secretRef` 引用） | `deploy-k8s.sh` 从 L2 生成 | Pod 环境变量 | Deployment 靠 `cops.vectorman.cn/secret-checksum` 注解感知变化并滚动 |

关键推论：**轮换只能从 L1 改**。直接改 L2/L3 都会在下一次部署被 L1 重渲染覆盖。

补充（2026-12-09 变更）：**本机镜像文件 `/home/xiaoy/.github.env` 已删除**（连同两份 `.bak`，用 `shred`）。
它最后修改于 2026-12-06，12-09 那轮轮换的值全都不在里面，且含 6 个 GitHub 侧已删除的键
（`AGENT_PROVIDER_API_KEY`、`COMMON_SIMPLE_PASSWORD`、`DEPLOY_PASSWORD`、`GSE_AGENT_TOKEN`、
`PI_WEB_PASSWORD`、`VECTORMAN_AGENT_TOKEN`），留着只会误导。

**现在的可读副本**（GitHub Actions secret 本身只写不可读，取不回值）：

1. L2 主机文件 `/opt/cops/secrets/<unit>.env`（`600`）—— 每个服务当前生效的值，CI 每次部署覆盖；
2. 快照命令 `~/bin/cops-secrets-dump`（gs）→ `~/backup/cops-secrets/latest.env`（`600`），
   一条命令把两台机器上所有单元的密钥收拢成一份可读文件；轮换后跑一次即可。

## 2. 逐变量台账

长度单位为字符数；「主机文件」指 cloud3 `/opt/cops/secrets/` 下的对应文件，权限详见第 3 节。
「上次轮换」以 GitHub Secrets 的 `updated_at` 为准，该时间即最后一次写入时间。

### 2.1 部署主机凭据（SSH）

| 变量名 | L1 GitHub | L2 主机文件 | L3 k8s | 长度 | 上次写入 (UTC) | 影响面 | 轮换后验证 |
|---|---|---|---|---|---|---|---|
| `DEPLOY_HOST` | ✔ | — | — | 14 | 2026-09-16T02:45:31Z | 旧云主机（compose/native 单元的默认目标） | 部署日志「解析目标主机」步骤打印 host 与连通性 |
| `DEPLOY_USER` | ✔ | — | — | 5 | 2026-09-16T02:48:34Z | 同上 | 同上 |
| `DEPLOY_PORT` | ✔ | — | — | 2 | 2026-09-16T02:49:03Z¹ | 同上 | SSH 连通即通过 |
| `DEPLOY_PASSWORD` | ✔ | — | — | 11 | 2026-09-16T02:49:03Z | **deploy.yml 未引用**（历史遗留，sudo 用途已随 vectorman 迁 k8s 取消） | 无需验证；建议标为待清理 |
| `DEPLOY_SSH_KEY` | ✔ | — | — | 2601（OpenSSH RSA，38 行） | 2026-09-23T12:37:19Z | 旧云主机部署登录；指纹 `SHA256:UuXQdOEY…N72o` | 用该私钥 `ssh` 到 `DEPLOY_HOST` 返回主机名 |
| `DEPLOY_KNOWN_HOSTS` | ✔ | — | — | 95 | 2026-09-16T02:50:53Z | 同上，`StrictHostKeyChecking=yes` 用 | 指纹须等于实测 `ssh-keyscan` 结果 |
| `CLOUD3_DEPLOY_HOST` | ✔ | — | — | 14 | 2026-09-25T12:48:00Z | cloud3（全部 k8s 单元） | 同下 |
| `CLOUD3_DEPLOY_USER` | ✔ | — | — | 5 | 2026-09-25T12:48:01Z | cloud3 | 同下 |
| `CLOUD3_DEPLOY_PORT` | ✔ | — | — | 5 | 2026-09-25T12:48:02Z | cloud3 | 同下 |
| `CLOUD3_DEPLOY_SSH_KEY` | ✔ | — | — | 398（OpenSSH ED25519，7 行） | 2026-11-08T06:25:34Z | cloud3 部署登录；指纹 `SHA256:KkU/7jz3…CDhB8`，注释 `cops-ci-v2` | 该密钥须在 cloud3 `~/.ssh/authorized_keys` 中；实测 `ssh` 返回 `cloud3-16c16g` |
| `CLOUD3_DEPLOY_KNOWN_HOSTS` | ✔ | — | — | 103 | 2026-09-25T12:48:08Z | cloud3，`StrictHostKeyChecking=yes` | 指纹须等于 `ssh-keyscan -p <port>` 的 ED25519 结果 |

¹ `DEPLOY_PORT` 与 `DEPLOY_PASSWORD` 的 `updated_at` 完全相同，说明是同一次批量写入。

### 2.2 lems-cloud3 运行期密钥

`apps/lems-cloud3/app.conf`：
`REQUIRED_ENV="QINIU_ACCESS_KEY QINIU_SECRET_KEY QINIU_BUCKET QINIU_DOMAIN PRICE_SYNC_BASE_URL HOME_MARKET_GATEWAY_BASE"`
`SECRET_ENV="QINIU_ACCESS_KEY QINIU_SECRET_KEY EMS_API_STATIC_TOKEN EMS_DB_LINK EMS_ADMIN_PASSWORD EMS_USER_PASSWORD"`

| 变量名 | L1 GitHub | L2 `/opt/cops/secrets/lems-cloud3.env` | L3 `cops/lems-cloud3-secrets` | 长度 | 上次写入 (UTC) | 影响面 | 轮换后验证 |
|---|---|---|---|---|---|---|---|
| `QINIU_ACCESS_KEY` | ✔ | ✔ (600) | ✔ | 40 | 2026-09-22T01:53:43Z | 日报图片归档到七牛；**换掉会导致历史图片链接仍可用但新归档失败，需同时改七牛控制台** | 部署后容器内变量长度一致；触发一次 OCR 归档 |
| `QINIU_SECRET_KEY` | ✔ | ✔ (600) | ✔ | 40 | 2026-09-22T01:54:23Z | 同上 | 同上 |
| `EMS_API_STATIC_TOKEN` | ✔ | ✔ (600) | ✔ | 32 | 2026-11-13T03:20:30Z | ems 静态 token 鉴权，命中即 admin 全权限（读写均放行） | 见第 5 节四条实测 |
| `EMS_DB_LINK` | ✔ | ✔ (600) | ✔ | 98 | 2026-11-18T23:59:20Z | ems（lems）关系库连接串，v1.0.84 起指向 `pg.pg.svc:5432/ems`；口令段与 `EMS_DB_PASSWORD` 同值 | 部署后 pod 内变量存在；`/api/health` 的 database=healthy；设备树/电价能读出迁移数据（见第 8 节） |
| `EMS_ADMIN_PASSWORD` | ✔ | ✔ (600) | ✔ | 24 | 2026-11-19T05:31:40Z | 仅**空库建库**时写入 `setting.admin_password`；已有库不覆盖（改密走登录后接口）。不设=出厂默认 `admin` | 部署后 pod 内变量存在且与 secret 同值（sha256 比对）；现有库登录口令不受影响 |
| `EMS_USER_PASSWORD` | ✔ | ✔ (600) | ✔ | 24 | 2026-11-19T05:31:42Z | 同上，对应 `setting.user_password`；不设=出厂默认 `111111` | 同上 |

注：地址类变量在 `REQUIRED_ENV` 但**不在** `SECRET_ENV` —— 它们不属于密钥。URL/域名统一维护在 GitHub Repository variables，部署时由 `scripts/apply-repo-vars.sh` 注入单元 `.env`：

| Repository variable | 注入到 `.env` | 用途 |
|---|---|---|
| `LEMS_PRICE_SYNC_BASE_URL` | `PRICE_SYNC_BASE_URL` | 电网分时电价数据源 |
| `LEMS_HOME_MARKET_GATEWAY_BASE` | `HOME_MARKET_GATEWAY_BASE` | 官网主页 24 点/地市网关 |
| `LEMS_GD_METRIC_URL` | `GD_METRIC_URL` | 第三方 `gd_metric.csv` 下载地址 |
| `LEMS_SPOT_REPORT_WECHAT_HOST` | `SPOT_REPORT_WECHAT_HOST` | 公众号文章域名白名单 |
| `LEMS_FORECAST_BASE_URL` | `FORECAST_BASE_URL` | TimesFM 预测服务地址 |
| `LEMS_QINIU_DOMAIN` | `QINIU_DOMAIN` | 七牛对象存储访问域名 |
| `LEMS_OCR_BASE_URL` | `OCR_BASE_URL` | OCR 服务地址 |
| `LEMS_PRICE_GBM_BASE_URL` | `PRICE_GBM_BASE_URL` | GBM 对比算法的预测服务（ems v1.0.91 起），集群内 `http://model-price-gbm.cops.svc.cluster.local:8080`；空值=对比不启用 |
| `LEMS_PRICE_LEAR_BASE_URL` | `PRICE_LEAR_BASE_URL` | LEAR 对比算法的预测服务（ems v1.0.93 起），集群内 `http://model-price-lear.cops.svc.cluster.local:8080`；空值=对比不启用 |
| `GDPM_BASE_URL` | `GDPM_BASE_URL` | gdpm 官方披露接口地址（仅 gdpm 单元） |

`apps/gdpm` 的运行期密钥（2026-11-19 起）：`REQUIRED_ENV="GDPM_DB_LINK"` / `SECRET_ENV="GDPM_DB_LINK"`，值为 GitHub secret `EMS_DB_LINK`（deploy.yml 做一次名称映射：容器侧叫 `GDPM_DB_LINK`）。与 lems 共用同一个 PG 连接串，避免两处口令漂移。

`QINIU_BUCKET` / `QINIU_ZONE` 不是 URL，仍写在 `apps/lems-cloud3/.env`。

### 2.3 其他单元的密钥

| 变量名 | L1 GitHub | L2 主机文件 | L3 k8s Secret | 长度 | 上次写入 (UTC) | 引用单元 | 影响面 / 验证 |
|---|---|---|---|---|---|---|---|
| `GSE_AGENT_TOKEN` | ✔ | `vectorman.env` (600) | `vectorman/vectorman-secrets`（**已无消费者**） | 27 | 2026-11-09T06:41:08Z | —（2026-11-15 起 `apps/vectorman` 不再声明） | gse-agent 从 DaemonSet 改成 cloud3 宿主机 systemd 进程后，token 落在 `/opt/vectorman/gse-agent/conf/gse-agent.toml`（600），本管道只当存档、不再刷新。验证：`systemctl is-active vectorman-gse-agent` + console 上该 Agent 在线 |
| `COMMON_SIMPLE_PASSWORD` | ✔ | `pg.env`/`minio.env`/`mysql8.env` (600) | `pg/pg-secrets`、`minio/minio-secrets`、`mysql8/mysql8-secrets` | 11 | 2026-10-14T10:29:53Z | mysql8、minio、pg（经 `MINIO_ROOT_PASSWORD` 映射） | **一个值覆盖三个组件**（有意复用避免漂移）。验证：三者 Pod 均能连自身 DB/MinIO |
| `POSTGRES_PASSWORD` | ✔ | `pg.env` (600) | `pg/pg-secrets` | 48 | 2026-11-12T20:15:53Z | `apps/pg`（REQUIRED_ENV+SECRET_ENV） | Postgres 超级用户；换掉须同步改库内口令 |
| `LLMBM_DB_PASSWORD` | ✔ | `pg.env` (600) | `pg/pg-secrets` | 48 | 2026-11-12T20:15:55Z | `apps/pg`、`apps/llmbm` | llmbm 应用角色口令；注意 `cops/llmbm-pg` 里的 `LLMBM_PG_URL` 含该口令的连接串，轮换须一并重建 |
| `EMS_DB_PASSWORD` | ✔ | `pg.env` (600) | `pg/pg-secrets` | 48 | 2026-11-19T00:08:48Z | `apps/pg`（初始化脚本 `11-ems.sh`，仅空 datadir 时用） | ems 应用角色 `ems` 的口令；与 `EMS_DB_LINK` 连接串内的口令同值，**轮换必须两处一起改**（`gh secret set` 两个都改，再重跑 pg/lems 部署） |
| `PTDOC_DATA_KEY` | ✔ | `ptdoc.env`（旧云主机，600） | —（compose 单元） | 11 | 2026-09-16T03:19:19Z | `apps/ptdoc`（REQUIRED_ENV+SECRET_ENV） | ptdoc 数据加密 key；换掉会导致既有数据无法解密，**非必要不轮换** |
| `MODEL_TOKEN` | ✔ | `model-jev.env` (600) | `cops/model-jev-secrets`（key `AUTH_TOKEN`） | 11 | 2026-09-30T15:45:01Z | `apps/model-jev` | 公网 Bearer token，**名称映射**：secret 名 `MODEL_TOKEN` → 容器侧 `AUTH_TOKEN`。换掉须同步改调用方 pi-jev 的 `TYPESAFE_API_KEY` |
| `AGENT_PROVIDER_API_KEY` | ✔ | `model-agent.env`、`omp-web.env` (600) | `cops/model-agent-secrets`、`cops/omp-web-secrets` | 17 | 2026-10-01T10:33:20Z | `model-ocr`/`omp-web` | 上游模型供应商 key；换掉影响 OCR 与 omp-web 的模型调用 |
| `PI_WEB_PASSWORD` | ✔ | `model-agent.env` (600) | `cops/model-agent-secrets` | 11 | 2026-09-27T16:08:40Z | model-agent | Web 面板口令 |
| `VECTORMAN_AGENT_TOKEN` | ✔ | — | — | 11 | 2026-09-26T01:12:41Z | **deploy.yml 已不引用**（vectorman 迁 k8s 后由 `GSE_AGENT_TOKEN` 取代） | 建议标为待清理 |

补充说明：
- L3 中 `cops/llmbm-pg` 的 `LLMBM_PG_URL`（长度 100）是**派生值**（连接串内嵌口令），由 `pg` 单元部署时生成，不是独立 secret 来源。
- `pg-test` 命名空间是旧测试实例，其 `pg-secret` 已被 `pg/pg-secrets` 取代，属待清理对象。

## 3. 主机文件权限（cloud3 `/opt/cops/secrets/`）

目录 `drwxr-xr-x xiaoy:xiaoy`，文件全部 `600 xiaoy:xiaoy`（`deploy.yml` 用 `umask 077` + `chmod 600` 保证）：

| 文件 | 权限 | 变量 | 长度 |
|---|---|---|---|
| `lems-cloud3.env` | 600 | QINIU_ACCESS_KEY / QINIU_SECRET_KEY / EMS_API_STATIC_TOKEN / EMS_DB_LINK | 40 / 40 / 32 / 98 |
| `pg.env` | 600 | POSTGRES_PASSWORD / LLMBM_DB_PASSWORD / EMS_DB_PASSWORD / MINIO_ROOT_USER / MINIO_ROOT_PASSWORD | 48 / 48 / 48 / 5 / 11 |
| `vectorman.env` | 600 | GSE_AGENT_TOKEN | 27 |
| `model-agent.env` | 600 | AGENT_PROVIDER_API_KEY / PI_WEB_PASSWORD | 17 / 11 |
| `model-jev.env` | 600 | AUTH_TOKEN | 11 |
| `mysql8.env` | 600 | MYSQL_ROOT_PASSWORD | 11 |
| `minio.env` | 600 | MINIO_ROOT_USER / MINIO_ROOT_PASSWORD | 5 / 11 |
| `omp-web.env` | 600 | AGENT_PROVIDER_API_KEY / OMP_WEB_PASSWORD | 17 / 11 |
| `openbao.env` | 600 | OpenBao unseal keys / root token（JSON） | 见文件 |

`openbao.env` 是唯一的例外形态：内容是 JSON（`unseal_keys_b64`/`unseal_keys_hex`/`root_token`），不是 `KEY=VALUE`，因此不参与 `SECRET_ENV` 分发，由 OpenBao 单元单独使用。**该 root token 与 unseal keys 是集群级高危凭据，泄露等同于接管全部 secrets。**

## 4. 轮换方式（标准流程）

1. 生成新值（`openssl rand -hex 16` 或 `head -c 32 /dev/urandom | base64`）。
2. 写入 L1：`gh secret set <NAME> -R abrance/cops --env production`（或按仓库当前约定不带 `--env`）。
3. 刷新可读快照：部署完成后在 gs 上跑 `~/bin/cops-secrets-dump`（或直接看主机 `/opt/cops/secrets/<unit>.env`）。
4. 触发部署：改对应单元的 `apps/<unit>/.env` 触发路径（如升 tag）或 `workflow_dispatch` 指定 `app`，让 Deploy 重渲染。
5. 等待 `secret-checksum` 变化 → Deployment 自动滚动（**不要手工 `kubectl edit secret`，下次部署会被覆盖**）。
6. 按第 2 节「轮换后验证」逐条实测。
7. 在本文更新「上次写入」列。

不需要一并滚动的对象：`apps/lems-cloud3/app.conf` 的 `K8S_ROLLOUT` 同时列了 `deployment/emsdevice` 与 `deployment/lems`，但 `deploy-k8s.sh` 只给**真正引用该 Secret** 的工作负载打 checksum 注解。emsdevice 只挂 `emsdevice-config`（ConfigMap），不引用 `lems-cloud3-secrets`，因此密钥轮换不会让它重启。

## 5. `EMS_API_STATIC_TOKEN` 现状与轮换计划

- 当前长度 **32**（GitHub secret 于 2026-11-13T03:20:30Z 更新；宿主机 `/opt/cops/secrets/lems-cloud3.env`
  与 pod 内变量 sha256 一致）。早期文档里的「11 位偏短」已不适用。
- 命中即 admin 全权限（读写都放行），仍属高敏：只经 SECRET_ENV 下发，不进仓库。
- 2026-11-19 实测（去引号后使用）：`/api/spot-market/latest` → `code:0`、`/api/price` → 200；
  不带 token → `{"code":401,…}`；`/api/health` 200。
- 下次轮换走第 4 节流程，验收四条：旧 token 401；新 token 读接口 `code:0`；写接口返回参数校验错误
  而非 401；`/api/health` 全绿。
- 取值：从主机 `/opt/cops/secrets/lems-cloud3.env` 或 `~/backup/cops-secrets/latest.env` 读，均为裸值（不带引号）。

## 6. 可读副本的约定（2026-12-09 起）

原来这里写的是「本机镜像文件 `~/.github.env` 的约定」。该文件已删除，改为：

- **主机的 L2 文件是运行期真相**：`/opt/cops/secrets/<unit>.env`，`600`，属主 `xiaoy`，CI 每次部署覆盖。
- **快照**：gs 上 `~/bin/cops-secrets-dump` → `~/backup/cops-secrets/host-secrets-<时间戳>.env` + `latest.env` 软链，
  权限 `600`，目录 `700`。内容是裸 `KEY=VALUE`，可以直接 `grep KEY latest.env`。
- **快照不含**：部署私钥（文件在 gs `~/.ssh/`）、`*_KNOWN_HOSTS`（可用 `ssh-keyscan` 重建）、
  非机密常量（`QINIU_BUCKET` / `QINIU_DOMAIN` 等，也在单元 `.env` 里）。
- 这份快照是**明文**，只留在 gs，不进任何仓库；换机器或怀疑外泄时，按第 4 节流程整体轮换。
- 老文件为什么坑：多行值（私钥、`known_hosts`）若不整段加引号，`source` 时会被当成多条命令，值读成空或截断
  （历史上 `CLOUD3_DEPLOY_SSH_KEY` 就读成 0 长度）。新方案不再 `source` 这个文件，避免同类问题。

## 7. 明文外泄排查结论（2026-11-13）

扫描对象与结果：

| 范围 | 方法 | 结论 |
|---|---|---|
| cops 仓库全部 tracked 文件 | 用 24 个密钥值做字面量匹配 | 仅命中 `postgres` 这个**数据库名**（非密钥值，属误报） |
| cops 仓库 git 全历史 | `git log -S <value> --all` 逐个密钥值 | 无命中 |
| ems 仓库 tracked 文件 + 全历史 | 同上 | 无命中 |
| ems 前端产物 `OpenLEMS/web/dist`（86 文件 / 1.1 MB） | 字面量匹配 | 无命中 |
| cloud3 全盘（`/opt/cops`、`/home/xiaoy`、`/etc/netdata`，≤2 MB 文本） | 字面量匹配 + 权限检查 | 只在 `600` 的 `/opt/cops/secrets/*.env` 内出现，无世界可读副本 |

结论：**未发现明文泄露**。唯一需要关注的是 `openbao.env` 内含集群级 root token，已 `600` 且不在任何仓库中。

---

维护约定：新增部署单元时，同步更新第 2 节的表格与 `app.conf` 的 `SECRET_ENV`；新增主机时更新 2.1 节与 `hosts.yaml`。

## 8. EMS 关系库切 PostgreSQL（2026-11-19，v1.0.84）

链路：`apps/pg`（StatefulSet `pg-0`，namespace `pg`）建库 `ems` + 角色 `ems` → GitHub secret `EMS_DB_LINK`（`postgresql://ems:***@pg.pg.svc.cluster.local:5432/ems`）→ `/opt/cops/secrets/lems-cloud3.env` → Secret `cops/lems-cloud3-secrets` → 容器 `EMS_DB_LINK`。

- 存量迁移：`ems` 仓库 `OpenLEMS/services/s_db/cmd/sqlite2pg`（`-dry-run` 先看行数，再 `-truncate` 写入；工具会 `setval` 重置自增序列）。本次 19 张表 32598 行，2026-11-19T00:00Z 完成。
- 回退：把 `EMS_DB_LINK` 从 `SECRET_ENV` / GitHub secret 移除后重部，`config.yaml` 的 sqlite 默认连接仍有效，PVC 上 `db.sqlite3`（19MB，停机时刻 2026-11-18T23:57Z）保留未动。
- 验证：`/api/health` 的 `database=healthy`；`device` 4 / `setting` 27 / `gd_spot_metric` 6867 与 sqlite 源一致；`log` 表随运行增长（证明写入落在 PG）。

## 9. gdpm 写 PostgreSQL（2026-11-19，ems-gdpm v1.0.86+）

ems v1.0.84 把 lems 关系库切到 PG 后，gdpm（每天 08:20 的官方披露采集 CronJob）仍只写
`/app/out/db.sqlite3`，数据会写进一块没人读的库。处理过程：

1. 先 `GDPM_SUSPEND=true` 停调（提交 `06262ca`），避免继续产生孤儿数据；
2. ems 仓库 `tools/gdpm` 增加 `gdpm_db.py`：`GDPM_DB_LINK` 是 PG URI 时走 psycopg，否则 sqlite；
   SQL 沿用 `?` 占位，PG 分支翻成 `%s`，DDL 只把自增主键换成 `BIGSERIAL`；
3. 发 tag `v1.0.85`（首版，PG 写入报 `AttributeError: Connection has no attribute executemany`）、
   `v1.0.86`（psycopg 走 cursor，可用）、`v1.0.87`（摘要改按列名取值）；
4. cops `apps/gdpm`：`GDPM_IMAGE_TAG=v1.0.87`、`GDPM_SUSPEND=false`、`k8s.yaml` 从 Secret
   `gdpm-secrets` 注入 `GDPM_DB_LINK`（deploy.yml 映射自 `secrets.EMS_DB_LINK`）；
5. 手工触发一次 `kubectl create job --from=cronjob/gdpm`：Completed，写入 6190 条
   `origin=pm-api` 指标 + 1515 条采集元数据，`/api/spot-market/latest` 返回 2026-11-19。

注意：`gdpm` 的写入是整表重拉 + `ON CONFLICT DO UPDATE`，重复触发不会产生重复行
（复核 SQL：按 `report_date,run_date,dataset,scope,metric` 分组 `having count(*)>1` 为 0）。
