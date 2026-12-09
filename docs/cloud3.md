# cloud3 环境维护（k3s 单机）

本文件记录 `cloud3` 云主机上**人工做过的所有重要操作**，用于故障后按顺序重建。所有内容都在主机上手工执行过，不是设想。

> 与 `deploy.sh` 那套（GitHub Actions 推到旧云主机的 Docker Compose 流程）**部署实现不同**：cloud3 是独立的 k3s 主机，业务服务通过本仓库的 k8s CD 流程部署（见第八节）；本文件记录主机维护与集群级配置。

## 一、主机信息

| 项 | 值 |
| --- | --- |
| 公网 IP | `186.244.201.55`（= 出网 IP，1:1 NAT） |
| 内网 IP | `10.0.52.2` |
| 系统 | Ubuntu 24.04.1 LTS，内核 6.8.0-48 |
| 主机名 | `ser539375215934`（未改，`\h` 显示的是它） |
| 规格 | 16 GB 内存 / 68 GB 磁盘（用约 5%） |
| SSH | `ssh cloud3`（本机 `~/.ssh/config` 别名），端口 **35776**，密钥 `~/.ssh/id_rsa_xiaomi_host`，用户 `xiaoy`（sudo 组，**NOPASSWD**） |
| 入口 | 80 / 443 / 6443 / 10250 对公网开放；8472、2379、NodePort 段关闭 |

## 二、已装软件

| 软件 | 版本 / 位置 | 安装方式 |
| --- | --- | --- |
| k3s | `v1.37.0+k3s1`（bb7cf065，containerd 2.3.4），`/usr/local/bin/k3s` | `curl -sfL https://get.k3s.io \| sudo INSTALL_K3S_VERSION=v1.37.0+k3s1 sh -` |
| Helm | `v3.22.0+g144ca65`，`/usr/local/bin/helm` | 官方 `get-helm-3` 脚本 |
| Traefik | 3.7.13（chart `41.4.2+up41.4.0`，appVersion v3.7.12） | k3s 自带 HelmChart，**不是手工装的** |
| Gateway API CRD | chart `1.6.103`（规范 v1.6.1） | k3s 自带，仅 CRD，provider 未启用 |
| tmux / git / curl / vim / htop | 系统包 | 无需处理 |
| Docker | **未安装**（刻意不装，避免 iptables FORWARD DROP 破坏 k3s 网络） | — |

## 三、改过的配置（逐条都是人工动作）

### 1. SSH 免密登录
`/etc/ssh/sshd_config` 第 122 行 `PubkeyAuthentication no` → `yes`，然后 `systemctl restart sshd`。**装机默认是 no，密钥登录一直不通就是这条。**

### 2. 登录 shell 换成 bash（无需 root）
passwd 里的登录 shell 是 `/bin/sh`(dash)，`~/.bashrc` 不会被加载。**`chsh` 没执行过**，走的是 `~/.profile` 追加方案：

```sh
# ~/.profile 末尾
case $- in
  *i*) [ -n "$BASH_VERSION" ] || exec /bin/bash ;;
esac
```

### 3. `~/.bash_aliases`（Ubuntu 自带 `~/.bashrc` 会自动 source）
- 别名：`ls --color`、`ll`、`la`、`grep --color`、`df -h`、`free -m`、`ports`（`ss -tulpn`）
- 历史：`histappend`、`HISTCONTROL=ignoreboth:erasedups`、5 万条、上箭头前缀搜索
- PS1：`用户@主机:路径(黄色 git 分支)$`
- 环境变量：`XIAOY_EMAIL=1103098607@qq.com`、`XIAOY_ROOT_DOMAIN=xiaoyxq.top`、`XIAOY_DNS_PROVIDER=tencentcloud`、`export KUBECONFIG=$HOME/.kube/config`

### 4. 其他 shell 配置
- `~/.inputrc`：Tab 补全忽略大小写、不响铃
- `~/.tmux.conf`：鼠标、5 万行回滚、窗口从 1 开始编号、`prefix r` 重载

### 5. k3s 相关
- **对外 IP 加进服务端证书 SAN**（否则公网访问 6443 报 `x509: certificate is valid for ... not 186.244.201.55`）：
  `/etc/rancher/k3s/config.yaml.d/10-tls-san.yaml`
  ```yaml
  tls-san:
    - 186.244.201.55
  ```
  加完 `systemctl restart k3s`，动态证书会自动重签并带上该 IP。`/etc/rancher/k3s/config.yaml` 只有 `node-ip: 10.0.52.2`（k3s 自己写的）。
- **Traefik 开启 Let's Encrypt**（`kube-system/HelmChartConfig traefik`，不要用 `helm upgrade` 动 k3s 托管的 release）：
  ```yaml
  spec:
    valuesContent: |-
      additionalArguments:
        - "--certificatesresolvers.letsencrypt.acme.email=1103098607@qq.com"
        - "--certificatesresolvers.letsencrypt.acme.storage=/data/acme.json"
        - "--certificatesresolvers.letsencrypt.acme.httpchallenge.entrypoint=web"
      persistence:
        enabled: true
        size: 128Mi
  ```
  改完 k3s 的 helm-controller 会自动重跑 `helm-install-traefik` 并滚动重启 Traefik。
  2026-11-13 的现值里**没有** `pg` 入口（`--entrypoints.pg.address=:5432` 与 `ports.pg`）：它当初只为把 `pg-test` 的 Postgres 暴露到公网 30630 而加，随 `apps/pg` 单元上线一并移除（该单元的 PG 只留 ClusterIP，见 README 的 `pg` 行）。同一次操作里也删掉了 `pg-test` 的两条 `IngressRouteTCP`（`pg-tcp` 指向 30630 入口、`pg` 指向 443 上 `HostSNI(pg.186.244.201.55.sslip.io)` 透传）。改动前的 valuesContent 存档在主机 `/opt/cops/backup/traefik-config/valuesContent-before-pg-removal-20261113.yaml`。`mysql` 入口（30630 之外的 30514）保持不动。**persistence 必须开**：不开的话 `acme.json` 在 emptyDir，重启丢证书、反复重签会撞 Let's Encrypt 限流。

  **2026-11-18 恢复 `pg` 入口**（本机要直连 `pg` 实例）：`--entrypoints.pg.address=:5432` + `ports.pg`（`port: 5432`、`exposedPort: 5432`），不再用旧的 30630。改完 servicelb 给 Traefik Pod 加 `hostPort 5432`、Service 补 `nodePort 32357`，宿主机因此**在 5432 上接流量**（klipper 做 DNAT，仍然没有监听进程，`ss` 看不到属正常）。路由对象是 `apps/pg` 单元里的 `IngressRouteTCP pg`（`entryPoints: [pg]`、`HostSNI(*)`）。改前的 valuesContent 存档在 `/opt/cops/backup/traefik-config/valuesContent-before-pg-add-20261118.yaml`。
- **kubeconfig 给非 root 用户用**：`sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config && chown xiaoy:xiaoy ~/.kube/config && chmod 600`。注意 k3s 轮换客户端证书后这份拷贝会失效，重新复制即可。

### 6. 公网入口 / 证书（当前生效方案）
- 入口：k3s 自带 Traefik（servicelb/klipper 在 80/443 上做 DNAT；主机上没有监听进程，`ss` 看不到是正常的）
- 证书：Traefik 内置 ACME + HTTP-01，`acme.json` 落在 PVC `kube-system/traefik`（128 Mi，local-path），90 天自动续期
- **一个子域名 = 两条 IngressRoute**：`entryPoints: [web]` 不带 tls（挂 `redirectScheme` 中间件跳 https）+ `entryPoints: [websecure]` 带 `tls.certResolver: letsencrypt`
- **一条 IngressRoute 同时写 `[web, websecure]` + `tls` 是错的**：Traefik v3 只生成 websecure 路由器，80 端口 404，而且 HTTP-01 挑战同样 404

## 四、当前集群里的对象

| 对象 | 说明 |
| --- | --- |
| `kube-system/HelmChartConfig traefik` | 上面的 ACME + persistence 配置 |
| `kube-system/pvc traefik` | 存 `acme.json` |
| `cops/` 命名空间 | 由 CI 部署的应用单元：`lems-cloud3`（LEMS Deployment+Service+PVC `lems-data` 10Gi+2×IngressRoute，入口 `https://ems.xiaoyxq.top`；同单元还有 Modbus 从站 `emsdevice` Deployment+Service:1502，`strategy: Recreate`，tag 于 2026-11-13 从 `v1.0.56` 对齐到 `v1.0.64`——二进制与旧 tag 完全相同，见该单元 `.env` 注释）、`model-ocr`（Deployment+Service+2×IngressRoute，无状态）、`model-logcluster`（同上 + PVC `model-logcluster-state` 2Gi）、共享 `Middleware redirect-https` |
| `openbao/` 命名空间 | OpenBao 密钥管理，仓库第一个 helm chart 单元（期望状态 = `apps/openbao/values.yaml` 渲染官方 chart + `k8s.yaml`，CI 全自动，见 README「helm chart 单元」）；对象：StatefulSet `openbao`（OnDelete 策略）+ 内置 PVC `data-openbao-openbao-0` 10Gi + ConfigMap/ServiceAccount/ClusterRoleBinding + 2×IngressRoute + `Middleware redirect-https`；入口 `https://bao.xiaoyxq.top`，UI 在 `/ui/` |
| `demo/`（whoami deploy+svc、`IngressRoute whoami-http`/`whoami-tls`、`Middleware redirect-https`） | **临时验证用**，可作为新服务模板；不要了就 `kubectl delete ns demo` |
| `minio/` 命名空间 | 对象存储单元 `environment/minio`（CI 部署）：StatefulSet `minio` + Service + 4×IngressRoute（API 与控制台各 web/websecure 两条）+ `Middleware redirect-https`；数据在宿主机 `/opt/minio/data`（hostPath）。迁移前它是手工建的 `minio-test/`（PVC data-minio-0 + 两条手工 IngressRoute），搬迁步骤见下一小节 |
| `pg/` 命名空间 | Postgres 17 单元 `apps/pg`（CI 部署）：StatefulSet `pg` + Service `pg`（**ClusterIP + 一条 `IngressRouteTCP pg`**：集群外经 Traefik 的 `pg` 入口 `:5432` 进来，2026-11-18 恢复，无 HTTP 入口）+ PVC `data-pg-0` 10Gi（PGDATA 在 `/var/lib/postgresql/data`）+ ConfigMap `pg-init` + CronJob `pg-backup`（每天 03:00 Asia/Shanghai，`ttlSecondsAfterFinished: 86400`，`startingDeadlineSeconds: 3600`）。**失效域（2026-11-13 实测）**：备份三处落点里，MinIO（hostPath `/opt/minio/data`）与周日那份宿主机 `/opt/cops/backup/pg` **都在本机 `/dev/vda1`，与 PG 的 PVC 同一块盘**，只能扛「误删库 / 误删 PVC / 重建命名空间」，扛不住盘坏或宿主机丢失；真正的异地副本是 NAS `xiaoy@10.193.0.5:/pool1_8t/public/backup/pg`（另一台物理机、`/pool1_8t` 13T 可用，保留 14 份，每次上传后回读 sha256 对齐，不一致即 Job 失败）。异地私钥与 NAS 主机指纹在 `cloud3:/opt/cops/backup/pg-offsite-ssh/`（700，不进 git / Secret），由 CronJob 的 `offsite` 容器只读挂入。**NAS 落点访问控制**：该目录本身 `700`、dump/globals 文件 `600`（2026-11-13 收紧，此前 775/644，本地任意用户可读）；它所在的 Samba `[public]` 共享虽 `guest ok = yes`，但同时有 `valid users = xiaoy`，实测匿名 `tree connect` 返回 `NT_STATUS_ACCESS_DENIED`，且 NAS 445 未映射到公网（`186.244.201.55:445` refused）。即异地副本对匿名 SMB 不可读，剩余可读方仅为 NAS 上的 `xiaoy` 账号本身。它取代了手搓的 `pg-test`（后者只读封存，其两条 `IngressRouteTCP` 已删，数据仍在 PVC `pg-test/data-pg-0`；`llmbm` 角色口令已于 2026-11-13 轮换，见 [回滚手册](rollback-pg.md)） |
| `mysql8/` 命名空间 | 通用 MySQL 8 单元 `environment/mysql8`（CI 部署）：StatefulSet `mysql` + Service `mysql`；数据在宿主机 `/opt/mysql8/data`（hostPath），无 HTTP 接口。迁移前它是手工部署的 MySQL（PVC `data-mysql-0` + Secret，随旧命名空间已删），搬迁步骤见 [存档](archive/vikunja-removed-20261110.md) |
| `186.244.201.55.sslip.io` 的证书 | 已签发成功，作为端到端验证证据 |

新增服务的标准三步：DNS 加 A 记录指向 `186.244.201.55` → 确认解析生效 → 照抄 demo 的两条 IngressRoute（换 Host）。**顺序不能反**，反了就是签发 404 失败，会撞 Let's Encrypt 限流（同域名每小时 5 次失败 / 每周 5 张重复证书）。

`ems.xiaoyxq.top` 的 cloud3 路由由 `apps/lems-cloud3` 管理；DNS A 记录需指向 `186.244.201.55`。DNS 切换前该域名仍可能指向旧主机，Traefik 的 Let's Encrypt 证书签发要等解析更新后再验收。

### OpenBao 特化：初始化解封与日常 Unseal

`apps/openbao`（CI 管理）只保证**部署**，`bao operator init` / `unseal` 是人工动作，原因是 root token 的产生不允许自动化。

- **init 产物**：`/opt/cops/secrets/openbao.env`（权限 600，一个 JSON：`root_token`、`unseal_keys_b64`×5、`unseal_threshold`=3）；秘密文件不入库，但也**不要只依赖这一份**——建议把内容备份进密码管理器（首次 init 时的终端打印就是给你备份用的）。
- **重新 unseal**（Pod 重建/版本升级/节点重启后必做，因为封箱状态在内存）：

  ```sh
  export KUBECONFIG=$HOME/.kube/config
  python3 -c '
  import json, subprocess
  d = json.load(open("/opt/cops/secrets/openbao.env"))
  for k in d["unseal_keys_b64"][:d["unseal_threshold"]]:
      subprocess.run(["kubectl","-n","openbao","exec","openbao-0","--","bao","operator","unseal",k], check=True)
  '
  kubectl -n openbao exec openbao-0 -- bao status | grep Sealed   # 期望 false
  ```

- **为什么没有自动化 unseal**：cloud3 没有云 KMS，transit auto-unseal 需要再养一个 OpenBao，个人环境不值得；就按上面手工解，30 秒的事。
- **为什么 readiness 探针是关的**：见 `apps/openbao/values.yaml` 的注释——chart 默认 readiness 是 `bao status`，sealed 时 exit 2 会让 Pod NotReady，开着它首次部署与每日全量重建永远红。服务可用性由 CI 的 `K8S_HEALTH`/`PUBLIC_URL` 探 `/v1/sys/seal-status`（两种状态都 200）兜底，CI 部署**不等待** unseal。
- **改配置后应用**：chart 默认 `updateStrategyType: OnDelete`，改了 `values.yaml` 后 CI 会 apply 新期望状态，但 Pod 不会自动重建，需要 `kubectl -n openbao delete pod openbao-0` 触发（然后照上面重新 unseal）。

### MinIO 特化：从 `minio-test` 迁入 `minio`（PVC → hostPath）

迁移前 MinIO 是手工部署的：ns `minio-test`、PVC `data-minio-0`（5Gi local-path）、
Secret `minio-secret`、两条只带 `websecure` 的 IngressRoute。纳入 cops 后由
`environment/minio` 管理，命名空间改为 `minio`、数据改为宿主机 `/opt/minio/data`。

顺序上**必须先处理路由冲突，再合入单元格**：新旧两套 IngressRoute 的 Host 完全相同
（`minio.186.244.201.55.sslip.io` 与 `minio-console.186.244.201.55.sslip.io`），两边
同时存在时 Traefik 的两个路由器规则优先级相等，请求会随机落到其中一边——新实例还没
同步对象，就会出现间歇性 404。建议按下列顺序执行：

1. 准备好 hostPath 目录（属主交给 k8s.yaml 的 initContainer 修，为了看不到错误先手动建也可）：

   ```bash
   sudo mkdir -p /opt/minio/data && sudo chown 1001:1001 /opt/minio/data
   ```

2. 删掉旧的两条 IngressRoute（公网 API/控制台短暂不可用，**集群内部访问不受影响**，
   当时的应用消费者走 Service DNS 而不是公网入口）：

   ```bash
   kubectl -n minio-test delete ingressroute minio-api minio-console
   ```

3. 合入 `environment/minio` 单元格（PR1）→ CI 建出 ns `minio` 并拉起新实例。
   新实例起来后是**空库**，当时的消费者还指着旧的 `minio-test`，附件仍可读。

4. 在新 Pod 里把旧实例的每个 bucket 同步过来（`mc mirror` 会按需建目标 bucket）。
   在同一个集群里可以直接用 Service DNS 访问旧实例，不需要经过公网：

   ```bash
   kubectl -n minio exec minio-0 -- sh -c '
     mc alias set old http://minio.minio-test.svc.cluster.local:9000 "$MINIO_ROOT_USER" "$MINIO_ROOT_PASSWORD"
     mc ls old
     for b in $(mc ls old | awk "{print \$NF}" | tr -d /); do mc mirror --preserve old/$b local/$b; done
     mc ls local'
   ```

   同步后逐桶核对对象数与总量（`mc du old/<bucket>` 对 `mc du local/<bucket>`），
   并保留一份对象清单文本（`mc ls --recursive` 输出）作为回滚凭据。

5. 把消费方的 S3 endpoint 从 `http://minio.minio-test.svc.cluster.local:9000` 改成
   `http://minio.minio.svc.cluster.local:9000`（属于 PR2 的内容），重启后验一次附件下载。

6. 确认无误后再删旧资源：先 `kubectl -n minio-test get all` 留一份快照，再
   `kubectl delete ns minio-test`。`minio-secret` 随命名空间一起消失，这也是
   root 凭据必须同时进 GitHub Secrets 的原因（否则下次重建就找不回凭据）。

已知代价（有意接受）：控制台入口仍对公网开放，且登录用的就是 root 账号；root 口令与
mysql8 的 root 口令同值（避免两侧漂移）。若要收紧，可去掉控制台的 IngressRoute 改用
`kubectl port-forward`，或给它加 Traefik basicauth 中间件。

### Vikunja（已下线）

2026-11-10 按用户决定彻底卸载：删掉命名空间 `vikunja`、MySQL 库 `vikunja` 与账号 `vikunja@%`、
MinIO bucket `vikunja`、仓库单元 `apps/vikunja/` 与 CI env 映射，DNS `vikunja.xiaoyxq.top` 一并撤销。
迁移（从手工部署搬进 `environment/mysql8` + `apps/vikunja`）、日常升级与备份恢复的历史记录存档在
[archive/vikunja-removed-20261110.md](archive/vikunja-removed-20261110.md)。

## 五、网络事实

- `docker.io` 与 `ghcr.io` 都能直连：token/manifest/blob 全通，实测 6.9 / 7.9 MB/s，**不需要镜像加速器，也不需要旧云主机那套 `ghcr.chenby.cn` 替换**
- 80/443 上的 404 是 Traefik 默认页，不是故障
- 未认证访问已确认被拦：`https://186.244.201.55:6443/api` → 401，kubelet 10250 → 401
- **出口 IP 在境外（美国 Colorado），部分境内源站不回包**：`pm.gd.csg.cn` 是最典型的一例 —— TCP 443 建连成功、TLS 握手成功，但 HTTP 响应体永远是 0 字节；同一 URL 从 cloud2（上海）和本机（深圳）都是 200 / 2561 bytes。不是 MTU 黑洞（pypi 192KB 响应正常）。
  **2026-12-09 更新：这条路径已废。** 实测 cloud3 直连 `pm.gd.csg.cn` 恢复（302），而 cloud2 反而 25s 超时、响应体 0 字节 —— 原来「境内出口」的方向整好反了。因此 `apps/gdpm-proxy` 单元与 lems/gdpm 里的 `HTTP(S)_PROXY` 注入全部下线，两边都直连。教训：源站对来源 IP 的策略会变，别把绕行方案当成长期事实；判断「是不是源站不回包」永远要在**多个出口**上同时测。

地址来源是 `/opt/easytier/config/default.conf` 的固定配置（不是 DHCP），正常不会漂；改 mesh 网段时按上面两处一起改。

## 六、故障后重建顺序

1. 云厂商侧：放行 35776(SSH) / 80 / 443 / 6443 / 10250
2. 建 `xiaoy` 用户并入 sudo 组，配 NOPASSWD
3. 本机 `ssh-copy-id -p 35776`，确认 `ssh cloud3` 免密；**若不通先查 `/etc/ssh/sshd_config` 的 `PubkeyAuthentication`**
4. 写 `~/.profile` 的 exec bash、`~/.bash_aliases`、`~/.inputrc`、`~/.tmux.conf`
5. 装 k3s：`curl -sfL https://get.k3s.io | sudo INSTALL_K3S_VERSION=v1.37.0+k3s1 sh -`
6. 加 `config.yaml.d/10-tls-san.yaml` → `systemctl restart k3s`
7. apply 第三节的 `HelmChartConfig traefik`，等 PVC Bound、Traefik 的 args 里出现 acme 参数
8. 拷 kubeconfig 到 `~/.kube/config`（600），装 helm
9. 建业务命名空间 + Service + 两条 IngressRoute
10. 验签：`curl -o /dev/null -w '%{http_code} %{ssl_verify_result}' https://<域名>/` 期望 `200 0`；`openssl s_client -servername <域名> -connect 186.244.201.55:443 | openssl x509 -noout -issuer` 期望 Let's Encrypt

## 七、坑清单（都实际踩过）

| 现象 | 原因 / 处理 |
| --- | --- |
| 密钥登录一直要密码 | `PubkeyAuthentication no`（默认值），改 yes |
| `kubectl` 忽略 `~/.kube/config` | 本机/主机的 `kubectl` 是 k3s 二进制，不带 `--kubeconfig` 时读 `/etc/rancher/k3s/k3s.yaml`；用 `export KUBECONFIG=$HOME/.kube/config` |
| 合并 kubeconfig 后证书坏掉（`unable to load root certificates`） | `kubectl config view -o json` 会输出 `DATA+OMITTED` 抹掉证书；要用 `kubectl config view --raw --flatten`，且两份配置的 cluster/user 不能都叫 `default`（先 `rename-context`） |
| Let's Encrypt 报 `invalidContact ... forbidden domain "example.com"` | ACME email 不能用 example.com，填真实邮箱 |
| HTTP-01 挑战 404 / `invalid authorization: 403` | 见第三节第 6 条：路由必须拆两条 |
| 改完 HelmChartConfig 立即签证书失败 | Traefik 滚动重启期间的挑战请求被旧 Pod 接走；等 `rollout status` 完成再试，或 `rollout restart` 重来 |
| `visudo` 相关 | 自定义 sudo 规则放 `/etc/sudoers.d/`，文件名**不能带点**，权限 440，改完 `visudo -c` |
| 新 Pod 一直 `Pending`，事件报 `Insufficient cpu`，但机器明明很闲 | k8s 在只写 `limits` 时会把 limits 复制成 requests，于是 limits 大的单元隐式占满调度额度（`apps/model-ocr` 的 8 核 vs 节点 16 核；实测节点 requests 达 99%，连 100m 的 `environment/mysql8` 都调度不上）。处理：给这类单元补显式 `requests`（只是调度保底，上限仍是 limits） |
| 降低 requests 后单副本 Deployment 的滚动卡死 | 改了 requests 的那次部署会自锁：默认 `maxUnavailable=0` 要求新 Pod 先调度成功才删旧 Pod，而旧 Pod 还占着旧的调度额度 → 新 Pod `Pending`、`rollout status` 超时。处理：`kubectl -n <ns> delete pod <旧 Pod>` 手工打破（删掉即释放额度） |
| 在 MinIO Pod 里 `mc ls local` 报 `Access Denied` | 镜像里自带的 `/.mc/config.json` 存的是**迁移前**的 root 凭据，而 root 口令已换成 `COMMON_SIMPLE_PASSWORD`。处理：用 `mc alias set chk http://127.0.0.1:9000 "$MINIO_ROOT_USER" "$MINIO_ROOT_PASSWORD"`，后续用 `chk` 这个别名 |

## 八、接入 cops CD

cloud3 作为第二台主机接入 `cops` 的 CD（多主机 + k8s 部署模式），机制细节见仓库根
[README.md](../README.md) 的「k8s 部署模式」与 [cloud3-k8s-cd-design.md](cloud3-k8s-cd-design.md)。

登记方式：仓库根 `hosts.yaml` 里的 `cloud3` 段声明 `drivers: k8s` 与五个 Secret 名字；
单元在 `app.conf` 里写 `DEPLOY_TARGET=cloud3`。CI 侧需要的 Secret：

| Secret | 值 |
| --- | --- |
| `CLOUD3_DEPLOY_HOST` | `186.244.201.55` |
| `CLOUD3_DEPLOY_USER` | `xiaoy` |
| `CLOUD3_DEPLOY_SSH_KEY` | **CI 专用私钥**（`ssh-keygen -t ed25519 -f cops-deploy-cloud3 -C cops-ci`），公钥追加到主机的 `~/.ssh/authorized_keys` |
| `CLOUD3_DEPLOY_PORT` | `35776` |
| `CLOUD3_DEPLOY_KNOWN_HOSTS` | 主机公钥（可选；缺省时 CI 用 `ssh-keyscan` 临时获取） |

主机侧前置（一次性，**漏了会以 `mkdir: cannot create directory '/opt/cops': Permission denied` 失败**）：

```bash
sudo mkdir -p /opt/cops/secrets
sudo chown -R xiaoy:xiaoy /opt/cops     # CI 以 xiaoy 身份同步单元目录与密钥文件
```

部署时发生的事：CI 在 runner 侧用 `scripts/render-k8s.py` 把 `k8s.yaml` + `.env` 渲染成
`rendered.yaml` → 目录同步到 `/opt/cops/<scope>/<name>/` → 执行 `scripts/deploy-k8s.sh`
（`kubectl apply` → `rollout status` → 从主机 curl Service 的 ClusterIP 探活 → 可选探公网入口）。

两条与云主机环境强相关的注意事项：

- **kubeconfig**：`deploy-k8s.sh` 通过 `ssh host "bash -s"` 执行，非交互 shell 不会加载
  `~/.bash_aliases` 里的 `KUBECONFIG`，所以脚本里显式指向 `~/.kube/config`（见第三节第 5 条）。
- **k3s 托管的 Helm release 不要动**：`traefik` / `traefik-crd` / `gateway-api-crd` 由 k3s 的
  HelmChart 控制器管理，`helm upgrade` 会与其抢同一份 release。

## 九、未做 / 待决策

- **`systemReserved` / `kubeReserved` 已设并生效（2026-11-13 落地）**。此前两者都是 `null`（`kubectl get --raw /api/v1/nodes/<node>/proxy/configz`），pod 的可分配额里没有为 k3s、containerd、netdata、journald 这些系统进程留内存，2026-11-09 的整机 OOM 因此没有任何缓冲。现行配置（按实测非 pod 进程 RSS 合计 2.38 Gi、留一倍余量）：

  ```yaml
  # /etc/rancher/k3s/config.yaml
  # 注：enforce-node-allocatable 含 system-reserved 时 kubelet 强制要求 --system-reserved-cgroup，
  # k3s 未配 cgroup 层级，故只做容量预留（下调 allocatable），不做 cgroup 强制。
  # eviction-hard 显式设置会覆盖默认值，故必须同时写回磁盘阈值，否则丢失磁盘驱逐保护。
  kubelet-arg:
    - "system-reserved=cpu=500m,memory=1Gi,ephemeral-storage=5Gi"
    - "kube-reserved=cpu=500m,memory=1Gi,ephemeral-storage=5Gi"
    - "eviction-hard=memory.available<500Mi,imagefs.available<5%,nodefs.available<5%"
  ```

  生效后的 `configz`：
  ```
  systemReserved: {'cpu': '500m', 'ephemeral-storage': '5Gi', 'memory': '1Gi'}
  kubeReserved:   {'cpu': '500m', 'ephemeral-storage': '5Gi', 'memory': '1Gi'}
  evictionHard:   {'imagefs.available': '5%', 'memory.available': '500Mi', 'nodefs.available': '5%'}
  enforceNodeAllocatable: ['pods']
  ```

  **这只是调度侧扣减，不是 cgroup 硬隔离。** `enforceNodeAllocatable` 仍只有 `pods`，系统进程本身没有被限制在独立 cgroup 里；作用是让 pod 的 allocatable 变小，从而 kubelet 不再把系统进程的内存也算成"可分配"，避免 pod 挤满整机。真要硬隔离必须给 k3s 配 `--system-reserved-cgroup` / `--kube-reserved-cgroup` 的 cgroup 层级，k3s 目前没做。

  **必须重启 k3s 才生效**（`kubelet-arg` 只在校验通过的启动阶段读取，`SIGHUP` 不重新加载）。**不需要重启整机**，`sudo systemctl restart k3s` 即可，且**实测不会重建 pod**（详见第十节）。

  **两个必须记住的坑：**

  1. **把 `system-reserved` 加进 `enforce-node-allocatable` 会让 k3s 直接拒绝启动。** kubelet 校验：`enforceNodeAllocatable` 含 `system-reserved` 时必须同时提供 `--system-reserved-cgroup`，k3s 没配 cgroup 层级 → 启动失败。实测后果是 **3.5 分钟的崩溃循环**（systemd 反复重启 k3s，节点 NotReady），必须改回只留 `pods` 才能起来。所以上面配置里**没有** `enforce-node-allocatable` 这一行，保持默认 `pods`。
  2. **显式写 `eviction-hard` 会整体覆盖默认值，不是追加。** 默认 `eviction-hard` 含 `nodefs.available<5%`、`imagefs.available<5%`；只写 `memory.available<500Mi` 会把磁盘两项抹掉，等于关掉磁盘驱逐保护。必须像上面那样把三项一起写上。

  **实测结果（2026-11-13 15:56:04 UTC 重启 k3s 后）：**

  | 项 | 值 |
  | --- | --- |
  | allocatable memory | 15.61 Gi → **13.13 Gi**（`13763648Ki`） |
  | 已分配 requests | **9516Mi = 69.2%**（cpu 5120m = 34%，limits 内存 25642Mi = 190% 属正常超卖） |
  | Pod 总数 | **31 个，零重建** |
  | 长期 pod `creationTimestamp` | 全部早于本次重启：coredns `2026-09-25T10:35:52Z`、model-logcluster `2026-09-25T13:40:17Z`、openbao-0 `2026-10-05T02:32:06Z`、minio-0 `2026-10-14T14:52:16Z`、mysql-0 `2026-10-14T15:11:29Z` |

  回滚：删掉这几行 `kubelet-arg` 再 `systemctl restart k3s`（同样不重建 pod）。

- **Gateway API 暂不启用**（CRD 已随 k3s 装好，但 provider 关闭）。原因：Gateway API 的 listener TLS 只能引用 Secret，Traefik 内置 ACME 挂不上去，等于要额外引入 cert-manager + 腾讯云 DNS webhook。触发重新评估：多人/多团队自助开通子域名、需要 TCP/UDP/gRPC、需要标准化灰度语义、或想换掉 Traefik。
- 泛域名证书（`*.xiaoyxq.top`）未启用。方案：Traefik ACME DNS-01 + lego 的 `tencentcloud` provider（`TENCENTCLOUD_SECRET_ID` / `TENCENTCLOUD_SECRET_KEY`），好处是以后加服务连 DNS 都不用动。密钥只放 k8s Secret，**不入库**。
- `demo` 命名空间是验证残留（whoami + sslip.io 证书），可按需删除：`kubectl delete ns demo`。
- 旧主机的 `model-logcluster_state` 卷按计划保留一周（到 2026-10-02）后再删；迁移时的状态快照备份在 cloud3 的 `/opt/cops/backup/model-logcluster-state-2026-09-25.tgz`（sha256 `377f2e7b…`）。
- **`mysql8` 目前没有定时备份**：库与账号由各应用自行创建，备份口径随应用而定。可选：给需要的库加一个每日 `mysqldump` 的 CronJob（落 `/opt/cops/backup/`，需轮换），或继续手工导。触发条件：数据开始明显增长，或发生过一次“想回滚但没 dump”。
- MinIO 控制台入口仍对公网开放（登录用 root 账号，口令与 mysql8 的 root 口令同值）。收紧方式：去掉控制台 IngressRoute 改 `kubectl port-forward`，或加 Traefik basicauth 中间件。

## 十、重启 k3s 不重建 pod 的实测（2026-11-13 复核）

**结论：`systemctl restart k3s` 不会重建任何 Pod，容器的 `creationTimestamp` 与 `restartCount` 都不变。**这是可以放心重启 k3s 改 `kubelet-arg` 的依据。

**一、机制**：k3s 的 systemd unit 是 `KillMode=process`，只杀主进程，不杀 cgroup 里的其他进程。containerd（独立 unit）与它管理的容器因此不受影响；kubelet 重新拉起后直接接管现存容器，不重建。

```
$ systemctl show k3s -p KillMode -p ExecMainStartTimestamp
KillMode=process
ExecMainStartTimestamp=Sun 2026-11-08 06:15:42 UTC

$ ps -o lstart,etime -p <containerd pid>
Sun Nov  8 06:15:47 2026  5-09:07:08 containerd
```

注意 containerd 与 k3s 是同一次操作里重启的（06:15:42 / 06:15:47），但容器仍存活——因为 containerd 重启不会杀 shim 进程，容器进程树仍挂在 containerd-shim 下。

**二、实证**：2026-11-08 06:15:42 那次 `systemctl restart k3s` 之后，下列 Pod 的 `creationTimestamp` **全部早于这次重启**，且 `restartCount` 未因此增加：

| Pod | creationTimestamp | 早于重启 |
|---|---|---|
| `kube-system/coredns-577d995dff-46bxs` | 2026-09-25T10:35:52Z | 44 天 |
| `cops/model-logcluster-d58dd8d95-l9kqc` | 2026-09-25T13:40:17Z | 44 天 |
| `openbao/openbao-0` | 2026-10-05T02:32:06Z | 34 天 |
| `minio/minio-0` | 2026-10-14T14:52:16Z | 25 天 |
| `mysql8/mysql-0` | 2026-10-14T15:11:29Z | 25 天 |

**三、下次怎么自己验**：重启前后各跑一次，两次输出必须完全一致（`diff` 无输出）：

```bash
kubectl get pods -A -o jsonpath='{range .items[*]}{.metadata.creationTimestamp} {.metadata.namespace}/{.metadata.name} {.status.containerStatuses[0].restartCount}{"\n"}{end}' | sort > /tmp/pods-before.txt
sudo systemctl restart k3s   # 等 k3s ActiveEnterTimestamp 更新、node 回到 Ready
kubectl get pods -A -o jsonpath='{range .items[*]}{.metadata.creationTimestamp} {.metadata.namespace}/{.metadata.name} {.status.containerStatuses[0].restartCount}{"\n"}{end}' | sort > /tmp/pods-after.txt
diff /tmp/pods-before.txt /tmp/pods-after.txt && echo "无 pod 重建"
```

**边界**：这条实测只覆盖 `systemctl restart k3s`（kubelet 参数变更走这条路径）。**重启整机、`systemctl restart containerd`、节点 NotReady 超过 `pod-eviction-timeout` 都不在此列**——那些会真的重建 Pod。

## 2026-12-09 下线：minio / mysql8 / openbao / pg-test / demo

owner 确认这三个中间件与两个测试命名空间都没在用，全部下线（单元从 `apps/openbao`、`environment/{minio,mysql8}` 删除）：

- **minio** —— 无消费者；bucket 只有空的 `pg-backup` 与 `test-bucket`（数据 `/opt/minio/data` 800K，已备份）
- **mysql8** —— 无消费者；库内只有 `information_schema`/`mysql`/`performance_schema`/`sys`，**零应用库**（数据 `/opt/mysql8/data` 210M 全是 innodb 系统文件）
- **openbao** —— 无消费者且一直处于 `sealed`，等于没启用过
- **pg-test** —— 空库（PVC `pg-test/data-pg-0` 8K）
- 顺带记录：`mysql8` 的 pod env 里口令是 11 字符、k8s Secret 是 24 字符 —— 说明 12-09 轮换后 **StatefulSet 没滚动**（`改 Secret 不会触发重启`），这条已写进 `docs/troubleshooting.md`。
