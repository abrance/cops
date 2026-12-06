# cops

云主机服务的 GitOps CD 仓库。本仓库是部署期望状态的唯一事实源：修改 `apps/<app>/`（应用）或 `environment/<name>/`（应用依赖的环境组件）下的文件并合入 `main`，GitHub Actions 会把该单元同步到云主机并应用。

## cloud3 服务部署规则

1. **默认走 cops 单元**：cloud3 上新增或变更服务，必须纳入本仓库 `apps/<name>/` 或 `environment/<name>/`，并走 CI 渲染、同步和部署；不要在主机上临时手工执行 `helm install` 或 `kubectl apply` 部署服务。
2. **例外须说明并报备**：仅集群级组件（如 k3s 自身、Traefik、CRD、Gateway API）或确实无法适配 cops 单元的情况可例外；实施前须写明原因并报给参谋长。

> cloud3 的 k8s 单元指 `apps/<name>/k8s.yaml`（经 CI 渲染后 apply 到 k3s）。`apps/ptdoc` 等是旧云主机 Docker Compose 流程的目录；LEMS 由 cloud3 的 `apps/lems-cloud3` 管理。

## 架构

```text
开发者 / PR ──► cops(main) ──► GitHub Actions ──SSH──► 云主机
                                 │                     ├─ 同步 /opt/cops/apps/<app>
                                 │                     ├─ 同步 /opt/cops/environment/<name>
                                 │                     ├─ default：docker compose pull / up -d
                                 │                     └─ cloud3：kubectl apply / rollout / 健康检查
                                 └─ 凭据来自 GitHub Secrets
```

- 目录约定：`apps/<名字>/` 是应用；`environment/<名字>/` 是**应用所依赖的环境组件**（中间件等），两者内容布局完全一致（`compose.yaml` + `.env` + `app.conf`），只是同步到云主机的根目录不同（`/opt/cops/apps/<名字>` 与 `/opt/cops/environment/<名字>`）。
- 触发方式：PR 只做编排校验不部署；合入 `main` 后只部署受影响单元；`workflow_dispatch` 可手动指定或全量；每天定时全量重建以纠正漂移。
- 镜像来源：应用镜像由各自源码仓库构建并发布；default 上的 Compose 部署使用 `ghcr.chenby.cn`，cloud3 使用 `ghcr.io`；本仓库不保存 registry 凭据。
- 密钥分层：SSH 主机 / 账号 / 私钥放 GitHub Secrets；运行期密钥放云主机 `/opt/cops/secrets/<名字>.env`（权限 600，不入库）。
- 部署模式：默认 `compose`（容器编排）；`app.conf` 声明 `DEPLOY_MODE=native` 的单元走发布包 + systemd 部署，见下文「native 部署模式」。

## 已纳管应用

| 应用 | 容器 | 镜像 | 说明 |
| --- | --- | --- | --- |
| `lems-cloud3` | `lems`、`emsdevice` | `ghcr.io/abrance/ems:v1.0.56`、`ghcr.io/abrance/emsdevice:v1.0.56` | cloud3（k8s），入口 `https://ems.xiaoyxq.top`；**有状态**，SQLite 与 Prometheus TSDB 在 PVC `cops/lems-data`（10Gi）；emsdevice 是 ess_demo Modbus 从站，lems 以 Service 名 `emsdevice:1502` 访问它 |
| `gdpm` | —（CronJob，无常驻容器） | `ghcr.io/abrance/ems-gdpm:v1.0.78` | cloud3（k8s）上的**官方披露接口日采集**：CronJob 每天 08:20（Asia/Shanghai）整表重拉 pm.gd.csg.cn 日频数据并写入 lems 的 sqlite（PVC `cops/lems-data`）；抓取失败只写 `gd_pm_fetch_run` 一行 `status=failed` 不写半份指标；出口经 cloud2 的 `gdpm-proxy`（境外 IP 打源站响应体恒 0 字节）；源码见 ems 仓库 `tools/gdpm` |
| `model-ocr` | `model-ocr` | `ghcr.chenby.cn/abrance/modelman-ocr` | PP-OCR 文字识别服务（MNN/CPU）；已迁 cloud3（k8s），lems 经公网入口 `https://ocr.xiaoyxq.top` 调用；源码仓库 [abrance/modelman](https://github.com/abrance/modelman) |
| `model-logcluster` | `model-logcluster` | `ghcr.chenby.cn/abrance/modelman-logcluster` | Drain3 日志模板聚类服务（Python/FastAPI）；只监听 `127.0.0.1:9103`；**有状态**，模板树持久化在命名卷 `model-logcluster_state`；源码仓库 [abrance/modelman](https://github.com/abrance/modelman) |
| `ptdoc` | `ptdoc` | `ghcr.chenby.cn/abrance/ptdoc` | Markdown 文档站；数据保留在 `/opt/ptdoc` |
| `sub2api` | `sub2api`、`sub2api-postgres`、`sub2api-redis` | `docker.io/weishaw/sub2api:latest`、`postgres:18-alpine`、`redis:8-alpine` | 自用 LLM 中转站（取代 new-api / litellm），default 主机（cloud2）；`RUN_MODE=standard`，只监听 `127.0.0.1:8080`，公网域名 `ai.xiaoyxq.top` 由宿主机 nginx 反代（vhost `/etc/nginx/sites-available/ai.xiaoyxq.top.conf`，不在本仓库）；上游账号/分组/密钥在后台里配，存 Postgres；**有状态**，PGDATA 在 `/opt/sub2api/pgdata`，其余在 `/opt/sub2api/{data,redisdata}` |
| `vectorman` | `gse-server`、`dataserver`、`console`、`gse-agent`（DaemonSet） | `ghcr.io/abrance/vectorman-server`、`docker.io/library/vectorman-gse-agent`（节点本地导入） | GSE 采集链路：三个服务端组件 + 每节点一个采集 Agent；cloud3（k8s），入口 `https://vectorman.xiaoyxq.top`（Agent RPC 走 `:30710` NodePort）；**有状态**，sqlite/tsink/redb 在 `hostPath /opt/vectorman-k8s/*`；源码仓库 [abrance/vectorman](https://github.com/abrance/vectorman) |
| `pg` | `pg` | `docker.io/library/postgres:17` | cloud3（k8s）上的 Postgres 17 单副本，集群外入口是 Traefik 的 `pg` 入口（TCP `:5432`，2026-11-18 恢复；另有 ClusterIP `pg.pg.svc:5432`，闸门只有口令 + scram）；**有状态**，PGDATA 在 PVC `data-pg-0`（10Gi，local-path）；pg_hba 收紧到集群 Pod 网段 + scram；备份 CronJob `pg-backup` 每天 03:00 `pg_dump -Fc` → MinIO `pg-backup` bucket（保留 14 天），周日另存宿主机 `/opt/cops/backup/pg`（28 天）；取代了手搓的 `pg-test` 实例 |
| `llmbm` | `llmbm` | `ghcr.io/abrance/llmbm:v0.2.0` | LLM 能力基准测试台（题库跑测 + 能力分）；cloud3（k8s），入口 `https://llmbm.xiaoyxq.top`（A 记录指向 cloud3 公网 IP，证书由 Traefik 自动签；旧 `llmbm.186.244.201.55.sslip.io` 已弃用）；**有状态**，结果库在 `pg` 单元的 `llmbm` 库（SQLite 卷 `cops/llmbm-data` 仅作回滚后端）；**单镜像**（api 进程内托管前端产物，容器端口 8787）；模型 Key 只在浏览器 localStorage，服务端不持有，故无运行期密钥；源码仓库 [abrance/llmbm](https://github.com/abrance/llmbm) |
| `openbao` | `openbao` | `quay.io/openbao/openbao` | 密钥/密码管理（Vault 的 OpenBao 发行版）；cloud3（k8s），入口 `https://bao.xiaoyxq.top`（UI 在 `/ui/`）；**有状态**，数据在 PVC `data-openbao-openbao-0`（10Gi）；**第一个 helm chart 单元**——期望状态 = `values.yaml` 渲染官方 chart + 本目录 `k8s.yaml`，见下文「helm chart 单元」 |
| `image2-web` | `image2-web` | `ghcr.io/abrance/image2-web:v0.1.0` | 图片生成 Web 站（单容器 Node：托管前端静态产物 + 反代 `/v1/*` 到 f-api，服务端注入上游 key）与 `/api/proxy-image`；cloud3（k8s），入口 `https://imagekit.xiaoyxq.top`；`/login` 口令页 + HMAC 签名 cookie 准入，`/api/health` 免登录给探活用；**无状态**（无 PVC、无数据库，生成记录在浏览器 IndexedDB）；两次运行期密钥 `FAPI_IMAGE_APIKEY`、`PASSKEY` 都必需，缺任一个部署失败且进程拒绝启动；源码仓库 [abrance/image2-web](https://github.com/abrance/image2-web) |

单元部署到哪台主机由 `app.conf` 的 `DEPLOY_TARGET` 声明（不写 = `default`），可选值见 [`hosts.yaml`](hosts.yaml)。当前 `lems-cloud3`/`gdpm`/`model-ocr`/`model-logcluster`/`model-forecast`/`model-jev`/`model-price-gbm`/`model-price-lear`/`llmbm`/`image2-web`/`openbao`/`pg`/`minio`/`mysql8` 在 `cloud3`，其余在 `default`。

## 已纳管环境组件

| 组件 | 容器 | 镜像 | 说明 |
| --- | --- | --- | --- |
| `ptdoc-qdrant` | `ptdoc-qdrant`、`ptdoc-qdrant-gateway` | `docker.io/qdrant/qdrant`、`ghcr.chenby.cn/abrance/ptdoc-qdrant-gateway` | ptdoc 的知识库：Qdrant 向量库 + 本地向量化网关；数据保留在 `/opt/ptdoc-qdrant`；`apps/ptdoc` 依赖它 |
| `minio` | `minio` | `docker.io/bitnamilegacy/minio:2025.7.23-debian-12-r5` | 对象存储（S3 兼容）；cloud3（k8s），入口 `https://minio.186.244.201.55.sslip.io`（API）与 `https://minio-console.186.244.201.55.sslip.io`（控制台）；**有状态**，数据在宿主机 `/opt/minio/data`（hostPath） |
| `mysql8` | `mysql` | `docker.io/library/mysql:8.4` | **通用** MySQL 8（不属于单个应用）：只跑 root 账号，库与账号由使用方按需创建；cloud3（k8s）；**有状态**，数据在宿主机 `/opt/mysql8/data`（hostPath） |

环境组件的规则与 apps 一致，额外几条：

- 名字在 `apps/` 与 `environment/` 之间必须唯一（密钥文件与容器名都按名字定位）。
- 环境组件**不要反向依赖任何 apps 单元**：网络、卷都用自己项目的默认对象，不引用 `external` 的 apps 网络。
- 宿主机的公网入口（TLS、域名反代，如 `qdrantgw.xiaoyxq.top` → `127.0.0.1:6335`）由 dockpanel/traefik 管理，不在本仓库范围；仓库只保证服务的回环监听端口。
- 同一次全量部署**不保证 environment 先于 apps 执行**。依赖关系靠各自的健康检查与重试兜住；主机重建后建议先手动触发环境组件，再触发应用。
- k8s 模式的环境组件与 apps 单元写法完全一致（`DEPLOY_MODE=k8s` + `k8s.yaml`），`environment/minio` 是这类参考实现。

## 目录结构

```text
.
├── apps/                  # 应用（一个目录 = 一个独立部署单元）
│   ├── lems-cloud3/       # cloud3 上的 LEMS 主应用（K8s；不含 emsdevice）
│   │   ├── app.conf
│   │   ├── .env
│   │   └── k8s.yaml
│   ├── gdpm/              # cloud3 上的官方披露接口日采集（CronJob，写 lems 的 sqlite）
│   │   ├── app.conf
│   │   ├── .env
│   │   └── k8s.yaml
│   └── ptdoc/
│       ├── app.conf
│       ├── compose.yaml
│       └── .env
├── environment/           # 应用依赖的环境组件（布局与 apps 相同）
│   └── ptdoc-qdrant/
│       ├── app.conf
│       ├── compose.yaml
│       └── .env
├── hosts.yaml             # 部署目标主机注册表（主机 → 部署驱动 + Secret 名字）
├── scripts/
│   ├── deploy.sh          # 在云主机上执行的部署脚本（compose / native）
│   ├── deploy-k8s.sh      # 在 k3s 主机上执行的部署脚本（kubectl apply + rollout + 探活）
│   ├── hosts.sh           # 查询 hosts.yaml（CI 与本地排障共用）
│   ├── check-registries.sh # 镜像源守卫：*_IMAGE 必须在该主机允许的 registry 内
│   ├── resolve-units.sh   # 计算本次要部署哪些单元（CI 的 resolve job 调用）
│   └── render-k8s.py      # 渲染 k8s 单元的 ${VAR}（在 runner 侧执行）
└── .github/workflows/
    └── deploy.yml         # 解析变更 → 校验 → 部署
```

## GitHub Secrets

在 `Settings → Secrets and variables → Actions` 配置：

| 名称 | 必填 | 说明 |
| --- | --- | --- |
| `DEPLOY_HOST` | 是 | 云主机地址 |
| `DEPLOY_USER` | 是 | SSH 用户 |
| `DEPLOY_SSH_KEY` | 是 | 部署用户对应的 SSH 私钥（整份 PEM，不设口令） |
| `DEPLOY_PASSWORD` | 否 | sudo 密码，仅 `DEPLOY_MODE=native` 且需提权的单元（vectorman）用 |
| `DEPLOY_PORT` | 否 | SSH 端口，默认 `22` |
| `DEPLOY_KNOWN_HOSTS` | 否 | 服务器 SSH 主机公钥，建议固定（不配置时用 `ssh-keyscan` 临时获取） |
| `PTDOC_DATA_KEY` | 是 | `ptdoc` 运行期密钥，用于加解密七牛 SecretKey；部署时下发到 `/opt/cops/secrets/ptdoc.env` |
| `FAPI_IMAGE_APIKEY` | 是 | `image2-web` 的上游 f-api key（`image2-web` 单元 `SECRET_ENV` 下的变量名与 secret 名同名）；服务端注入，不下发浏览器 |
| `IMAGE2WEB_PASSKEY` | 是 | `image2-web` 的站点登录口令（`SECRET_ENV` 里变量名是 `PASSKEY`，这里做一次名称映射）；同时是登录 cookie 的 HMAC 密钥 |
| `QINIU_ACCESS_KEY` | 是 | LEMS 七牛云 Access Key；部署时下发到对应单元的 `/opt/cops/secrets/<名字>.env` |
| `QINIU_SECRET_KEY` | 是 | LEMS 七牛云 Secret Key；部署时下发到对应单元的 `/opt/cops/secrets/<名字>.env` |

主机凭据按**每台主机一组**配置，名字登记在 `hosts.yaml`，值在 `deploy.yml` 的 `env:` 段映射（GitHub 不支持按变量名动态读 secret）。当前两台：

| 主机 | 部署驱动 | 需要的 Secret |
| --- | --- | --- |
| `default`（现有云主机） | compose / native | `DEPLOY_HOST`、`DEPLOY_USER`、`DEPLOY_SSH_KEY`（`DEPLOY_PORT` 未配置=默认 22；`DEPLOY_KNOWN_HOSTS` 未配置时用 `ssh-keyscan`） |
| `cloud3`（k3s 单机，见 [docs/cloud3.md](docs/cloud3.md)） | k8s | `CLOUD3_DEPLOY_HOST`、`CLOUD3_DEPLOY_USER`、`CLOUD3_DEPLOY_SSH_KEY`、`CLOUD3_DEPLOY_PORT`、`CLOUD3_DEPLOY_KNOWN_HOSTS` |

每台主机的 **host / user / key 必填**；**port 缺省 22**；**known_hosts 缺省时用 `ssh-keyscan` 临时获取**（建议固定下来）。

每台主机还声明两组策略字段：

| 字段 | 作用 |
| --- | --- |
| `drivers` | 该主机允许的部署模式（`compose` / `native` / `k8s`）；单元的 `DEPLOY_MODE` 必须在此列表内 |
| `registries` | 该主机允许的镜像源（如 `ghcr.chenby.cn docker.io` 与 `ghcr.io quay.io docker.io`）；单元的 `*_IMAGE` 必须在此列表内，由 `scripts/check-registries.sh` 在 PR 阶段强制 |

`registries` 存在的原因：镜像源按主机不同——旧主机用 `ghcr.chenby.cn`（该站只对它放行），cloud3 只能用 `ghcr.io`（访问前者会被 Cloudflare 拦成 403）。谁把 `*_IMAGE` 的 registry 换回去，PR 就红，不会拖到部署时才发现拉不动镜像。

新增主机：在 `hosts.yaml` 加一段 → 建这 5 个 secret → 在 `deploy.yml` 的 `env:` 段加 5 行映射。`scripts/hosts.sh check` 会校验注册表结构。

目标主机上的前置（一次性）：部署目录必须存在且对部署用户可写，否则同步步骤会报 `mkdir: cannot create directory '/opt/cops': Permission denied`。

```bash
sudo mkdir -p /opt/cops/secrets && sudo chown -R <部署用户>:<部署用户> /opt/cops
```

应用运行期密钥统一放 GitHub Secrets，由 CI 在部署前写入云主机的 `/opt/cops/secrets/<app>.env`（权限 600，不入库）。密钥通过 stdin 传输，不经过命令行，也不会落盘到 runner。

> **`vars` 与 `secrets` 的分工**：需要保密的取值放 secret（如 `COMMON_SIMPLE_PASSWORD`）；
> 不保密但会变、且被多个单元共用的取值放 repo variable（如 `COMMON_ADMIN_USERNAME`，
> 即 MinIO root 用户名）。两接都在 `deploy.yml` 的「下发运行期密钥」env 段静态映射，
> GitHub Actions 不允许按变量名动态读 secret 或 variable。
>
> 同一份值被多个单元复用时（如 MinIO root 口令 = mysql8 的 root 口令），只建一个
> GitHub secret，在 env 段映射成两个不同名字（参见 `MYSQL_ROOT_PASSWORD` 与
> `MINIO_ROOT_PASSWORD`），避免改一处忘了另一处导致两侧凭据漂移。

## 部署流程

1. 修改 `apps/<app>/`（应用）或 `environment/<name>/`（环境组件）下的期望状态并提交到 `main`。
2. 开 PR 后 Actions 先做编排校验，不触碰云主机；合入 `main` 后进入部署。
3. Actions 计算受影响单元列表（`<scope>/<名字>`，含每个单元的 `mode` 与 `target`），对每个单元执行：
   - 先跑镜像源守卫 `scripts/check-registries.sh`（单元的 `*_IMAGE` 必须在该主机的 `registries` 白名单内）
   - 再按模式校验：compose 跑 `docker compose config`；native 校验脚本与期望状态；k8s 跑 `scripts/render-k8s.py` 渲染
   - 通过 SSH 将目录同步到目标主机的 `/opt/cops/<scope>/<名字>/`（k8s 单元连渲染产物 `rendered.yaml` 一起同步）
   - 在目标主机上执行：compose/native 走 `scripts/deploy.sh`（拉镜像 → `up -d` → 等健康 → 探活）；k8s 走 `scripts/deploy-k8s.sh`（`kubectl apply` → `rollout status` → 探 Service 的 ClusterIP → 可选探公网入口）
4. 部署失败时 job 非零退出，容器日志会打印到 Actions 输出。

手动触发：`Actions → Deploy → Run workflow`，`app` 填 `<名字>`（在 `apps/` 与 `environment/` 中查找）或 `<scope>/<名字>`，留空表示全部。

## 新增一个应用

1. 新建 `apps/<app>/compose.yaml`，`name:` 设置为项目名。
2. 新建 `apps/<app>/.env` 写入非敏感变量（镜像、端口、profile 等）。
3. 新建 `apps/<app>/app.conf` 声明健康检查：

   ```bash
   APP_NAME=<app>
   HEALTH_CONTAINER=<健康检查的容器名>
   HEALTH_TIMEOUT=180
   HEALTH_URL=http://127.0.0.1:<宿主机端口>/<健康路径>
   REQUIRED_ENV=<缺失即失败的变量名，空格分隔；可省略>
   ```

4. 若需要运行期密钥：
   - 在 `app.conf` 声明 `SECRET_ENV=<变量名，空格分隔>`；
   - 在 GitHub Secrets 建同名 secret（含值）；
   - 在 `deploy.yml` 的「下发运行期密钥」步骤 `env:` 下追加一行 `NAME: ${{ secrets.NAME }}`（GitHub 不支持按变量名动态读取 secret，故需显式声明）。

   CI 会在部署前把 `SECRET_ENV` 声明的变量写入云主机 `/opt/cops/secrets/<app>.env`，`deploy.sh` 自动作为额外的 `--env-file` 加载。**该文件由 CI 全量覆盖，`SECRET_ENV` 必须列出该应用全部需要下发的变量。**
5. 若应用在缺失某个密钥时会静默降级，把它写进 `REQUIRED_ENV`：`deploy.sh` 在启动前检查该变量非空，避免带着空密钥上线。`SECRET_ENV` 负责下发，`REQUIRED_ENV` 负责在服务器侧兜底校验。
6. 若需要与另一个单元（如 `apps/model-ocr`）的容器直接互访，见下节「跨单元互访」。

## 跨单元互访

不同单元的容器属于不同的 compose 项目，默认在两个网络里，互相不可达；而把服务端口绑到宿主机回环（`127.0.0.1:xxxx`）后，别的容器也访问不到宿主机回环。同机单元需要互访时，用一张固定名字的共享网络（跨主机则走公网入口，见 model-ocr 迁到 cloud3 后的调用方式）：

1. 双方都在 `app.conf` 里声明同一张网络（`deploy.sh` 会幂等创建，不依赖单元的部署顺序）：

   ```bash
   SHARED_NETWORKS="cops-shared"
   ```

2. 双方 `compose.yaml` 都声明为 `external`，并让需要互访的服务加入：

   ```yaml
   services:
     app-a:
       networks:
         - default
         - shared
   networks:
     shared:
       external: true
       name: cops-shared
   ```

3. 调用方用**容器名**当主机名，例如 `OCR_BASE_URL=http://model-ocr:8080`（写进调用方 `.env`）。

为什么网络要 `external` 且由 `deploy.sh` 创建：若两边都让 compose 自己创建同一名字的网络，先创建的那个会带上自己的项目标签，后一个单元执行时会因为标签不匹配直接报错。`deploy.sh` 按 `SHARED_NETWORKS` 幂等创建，就绕开了这个坑，也不依赖单元的部署顺序（全量部署不保证顺序）。

共享网络不改变对外暴露方式：被调用方仍只绑回环，公网入口与鉴权由宿主机反向代理决定。

> 当前仓库里没有在用 `SHARED_NETWORKS` 的单元（原有同机直连方案随 model-ocr 迁到 cloud3 而废弃）；这段保留作同机互访的参考做法。

## 新增一个环境组件

环境组件（应用依赖的中间件，如 `environment/ptdoc-qdrant/`）与应用的接入方式完全一样：同三个文件、同一套校验与部署流程，只把目录从 `apps/` 换成 `environment/`。额外注意：

- 名字在 `apps/` 与 `environment/` 之间必须唯一；重名会让 CI 在解析阶段直接失败。
- 不要反向依赖 apps 单元：网络与卷都用本项目默认对象，不要写 `external: true` 引用 apps 项目的网络。
- 数据用宿主机绝对路径，且与编排目录解耦（参见 `docs/best-practices.md`「数据与配置分离」）。
- 公网入口不进本仓库：容器只负责监听回环端口，域名/TLS 由云主机的 dockpanel/traefik 管。

## 回滚

把单元 `.env` 中的镜像 tag 改回上一个版本并提交。定时全量重建也会把服务器状态拉回仓库声明。

## native 部署模式

部分服务不交付容器，而是发布包（静态二进制 tarball）+ `systemd` unit。此类应用用 `DEPLOY_MODE=native` 声明，`scripts/deploy.sh` 会把部署交给应用自带的 `native/deploy-native.sh`，仍走同一套「改仓库 → 合入 main → 自动部署」流程。

与 compose 模式的差异：

- 校验阶段不跑 `docker compose config`，改为校验部署脚本语法与期望状态文件齐备。
- 产物在 `apps/<app>/.env` 中用 `NATIVE_ARTIFACT_URL` + `NATIVE_ARTIFACT_SHA256` 锁定，回滚即改回上一版本。CI 在 runner 侧下载并校验后暂存到云主机 `/opt/cops/cache/<app>/`；云主机直连 GitHub 不稳定，部署脚本优先用暂存文件，缺失时才回退下载。
- 需要 root 时，由 `native/deploy-native.sh` 用 `sudo -S` 提权；sudo 密码取 `DEPLOY_PASSWORD`，经 `SECRET_ENV` 下发到 `/opt/cops/secrets/<app>.env`，脚本读取后立即清除。
- 幂等由脚本内的期望状态哈希保证：期望状态不变时不重启服务。

> 当前仓库里没有 native 单元了：最后一个（`apps/vectorman/`）已于 2026-09 迁到
> cloud3 的 k8s（见下表与本文件「k8s 部署模式」）。native 路径仍保留在
> `scripts/deploy.sh` 里，`DEPLOY_MODE=native` 的单元按上述约定组织目录。

## k8s 部署模式

k3s 主机上的服务用 `DEPLOY_MODE=k8s` 声明，单元目录放 `k8s.yaml`（多文档 YAML）而不是 `compose.yaml`：

```text
apps/<name>/
├── app.conf      # DEPLOY_MODE=k8s / DEPLOY_TARGET=cloud3 / K8S_NAMESPACE / K8S_ROLLOUT / K8S_HEALTH
├── .env          # 镜像 + tag、端口、资源限制、域名（k8s.yaml 里用占位符引用）
└── k8s.yaml      # Deployment + Service (+ PVC) (+ IngressRoute)
```

与 compose 模式的差异：

- **变量渲染**：k8s 不认 `${VAR}`，由 `scripts/render-k8s.py` 在 runner 侧渲染成 `rendered.yaml`，再同步到主机。变量取自单元的 `.env`（镜像/端口/资源/域名）与 `app.conf`（`K8S_NAMESPACE` 等部署元数据，同名键覆盖 `.env`）。渲染时**未定义的变量直接失败**（`envsubst` 会静默替换成空串，把端口/镜像 tag 打成空值）。
  - 限制：渲染器不解析 YAML 结构（不引入 YAML 库依赖），因此**注释里也不能出现字面量占位符**——需要在注释里举例时写文字描述。
- **健康检查**：compose 靠 `HEALTH_CONTAINER` + `HEALTH_URL`；k8s 靠 manifest 里的 `readinessProbe`（由 kubelet 执行），`deploy-k8s.sh` 只做 `rollout status` 与探活，`K8S_HEALTH="Service:端口:路径"` 会从主机直接 curl Service 的 ClusterIP。
- **入口与证书**：容器不需要绑定宿主机回环端口；对外暴露用 `IngressRoute`，证书由 k3s 自带 Traefik 的 ACME 自动签发。**一条 IngressRoute 必须拆成两条**（`web` 跳转 + `websecure` 带 `tls.certResolver`），否则 80 端口和证书挑战都会 404，原因见 [cloud3.md](cloud3.md) 的坑清单。
- **镜像源**：k3s 主机用 `ghcr.io` 直连，旧主机用 `ghcr.chenby.cn`。按主机的差异见 [knowledge.md](docs/knowledge.md) 第 6 节。
- **单元互访**：k8s 用同一命名空间的 Service 名当主机名，不需要 `SHARED_NETWORKS`。
- **运行期密钥**：compose 路径把 `/opt/cops/secrets/<app>.env` 当 `--env-file` 加载；k8s 没有这个概念，所以 `deploy-k8s.sh` 会**在 `kubectl apply` 之前**把该文件变成命名空间里的 Secret（名字固定为 `<APP_NAME>-secrets`），单元的 manifest 用 `envFrom.secretRef` 引用它。要点：
  - 只有当单元的 `app.conf` 声明了 `SECRET_ENV` 时才做；声明了却没有密钥文件则直接失败（不带着空密钥上线）。
  - apply 是幂等的：内容没变不动注解，不白滚动。
  - 内容变了会把哈希写进 podTemplate 注解触发滚动——**改了密钥但不重启，Pod 还跑旧值**，与 ConfigMap checksum 是同一套道理。
  - 密钥本身仍不进仓库：GitHub Secrets → `/opt/cops/secrets/<app>.env`（CI 全量覆盖，见下面「运行期密钥」）→ k8s Secret → 容器。
- **状态数据**：单节点用 `hostPath`（简单、免二次搬迁），多节点或需要迁移能力时换 PVC（`local-path`）。两者都是「删 Pod 不丢数据」。`apps/model-logcluster` 用 PVC，`apps/vectorman` 用 hostPath。
- **ConfigMap 变更触发滚动**：`kubectl apply` 改 ConfigMap **不会**重启引用它的 Pod（kubelet 会同步文件内容，但进程不会重读配置——部署「成功」了却还跑旧配置，健康探测也看不出来）。`deploy-k8s.sh` 在 apply 后会把每个 Deployment / DaemonSet 引用的 ConfigMap 内容哈希写进 **podTemplate 注解**（`cops.vectorman.cn/configmap-checksum`），内容变 → 注解变 → 自动滚动；内容不变则不滚动（幂等）。**只有本单元 `k8s.yaml` 里声明的 ConfigMap 参与计算**，不碰别的单元。无 ConfigMap 的单元完全 no-op。

k8s 单元的 `app.conf` 字段：

```bash
DEPLOY_MODE=k8s
DEPLOY_TARGET=cloud3
K8S_NAMESPACE=cops
K8S_ROLLOUT="deployment/model-ocr"     # 需要等待 rollout 的对象，空格分隔可多个
K8S_HEALTH="model-ocr:8080:/healthz"   # Service:端口:路径，从主机 curl ClusterIP 探活
PUBLIC_URL="https://ocr.xiaoyxq.top/healthz"   # 可选：再从公网探一次
HEALTH_TIMEOUT=180
```

`K8S_ROLLOUT` 多个对象是**串行**等待，总超时共享 `HEALTH_TIMEOUT`；多个 Deployment 的单元要相应调大超时。

### helm chart 单元（第一条：`apps/openbao/`）

不想手写上千行 StatefulSet 时，期望状态可以只放 chart 的 values，由 CI 渲染官方 chart：

```text
apps/<name>/
├── app.conf      # DEPLOY_MODE=k8s + HELM_CHART/HELM_CHART_VERSION/HELM_CHART_REPO
├── .env          # PUBLIC_HOST 等（k8s.yaml 的变量；OPENBAO_IMAGE 供 registry 守卫校验）
├── k8s.yaml      # chart 表达不了的部分：Namespace + 两条 IngressRoute + Middleware
└── values.yaml   # chart 的自定义 values（其余用 chart 默认值）
```

部署时 CI 在 runner 侧把 `render-k8s.py` 的输出与 `scripts/helm-render.sh` 的输出拼接成
`rendered.yaml`（脚本内部 `helm repo add` + `helm template --version`，并过滤 chart 里带
`helm.sh/hook` 注解的 test 资源），主机侧照旧 `kubectl apply`。升级 chart = 改
`HELM_CHART_VERSION` + 更新 `values.yaml`，不用手改渲染产物。

注意事项（都踩过）：
- `render-k8s.py` 输出末尾**必须带换行**、`helm-render.sh` 输出以 `---` 开头，否则两份输出拼接处分隔符失效、两个文档粘成一个坏 YAML，ServiceAccount 之类的资源会静默缺失。
- `kubectl rollout status` 不支持 `updateStrategyType: OnDelete` 的 StatefulSet（openbao chart 默认就是 OnDelete），所以这种单元**不要写 `K8S_ROLLOUT`**，靠 `K8S_HEALTH` / `PUBLIC_URL` 探真实 API 兜底。
- chart 的 readiness 探针若依赖业务状态（如 `bao status` 在 sealed 时退出 2），会导致部署和每日全量重建永远红——可以在 values 里关掉 readiness，改为探恒 200 的接口（openbao 用 `/v1/sys/seal-status`）。

参考实现：`apps/openbao/`。

## 本地校验

## 本地校验

```bash
# 校验编排文件可渲染
docker compose --project-directory environment/ptdoc-qdrant \
  -f environment/ptdoc-qdrant/compose.yaml config

# 查看将要部署的单元（与 CI 的 resolve 完全同一份逻辑）
EVENT_NAME=push BASE_SHA=HEAD~1 HEAD_SHA=HEAD scripts/resolve-units.sh

# 主机注册表结构自检（缺字段/未知字段/非法驱动都会失败）
scripts/hosts.sh check

# 镜像源守卫（与 CI 的 validate 同一份逻辑）
scripts/check-registries.sh apps/model-ocr cloud3
scripts/check-registries.sh apps/ptdoc default

# k8s 单元的渲染校验（未定义变量、残留 ${...}、缺 apiVersion/kind 都会失败）
scripts/render-k8s.py apps/model-ocr > /dev/null
scripts/render-k8s.py apps/vectorman > /dev/null

# helm chart 单元额外校验（chart 可解析、values 合法、test 资源被过滤）
scripts/helm-render.sh apps/openbao > /dev/null

# 主机侧部署脚本语法
bash -n scripts/deploy.sh scripts/deploy-k8s.sh
```

## 说明

- `deploy.sh` 使用 `--remove-orphans`：当某个服务从编排文件中移除时，会停掉并删除该项目下多余的容器。它只影响容器，不会删除数据卷。
- 数据不随仓库走：`ptdoc` 的 SQLite 库挂载自 `/opt/ptdoc/data`，`ptdoc-qdrant` 的向量库挂载自 `/opt/ptdoc-qdrant/qdrant-storage`，cloud3 上的 `lems-cloud3` 使用 PVC `cops/lems-data`。GitOps 只管理编排与配置，删容器不丢数据。
- 全量部署不保证执行顺序：`apps/` 与 `environment/` 的单元在一次运行里平级展开（`max-parallel: 1`，按解析顺序）。依赖关系靠健康检查与重试兜住；主机重建后建议先手动触发环境组件。

## 文档

服务负责人请从 [`docs/README.md`](docs/README.md) 开始：

| 文档 | 内容 |
| --- | --- |
| [`docs/onboarding.md`](docs/onboarding.md) | 新增服务接入的完整步骤与模板 |
| [`docs/best-practices.md`](docs/best-practices.md) | 最佳实践与已踩过的坑 |
| [`docs/knowledge.md`](docs/knowledge.md) | 仓库知识：容器镜像源、配置位置与校验方式 |
| [`docs/troubleshooting.md`](docs/troubleshooting.md) | 部署失败、容器异常、数据问题的处理 |
