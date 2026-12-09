# 待办：主机侧配置纳入 GitOps（2026-12-09 记录，尚未实施）

> 现状：cops 只管「应用单元」（`apps/*`、`environment/*`），主机侧的配置与脚本完全在仓库之外。
> 结果是主机重建会丢、人工改动无人发现，也是「期望状态与线上不一致」的唯一剩余来源。
> 本文只记录问题与候选方案，**不动手**；结构定下来之后单独一轮实施。

## 一、现在没纳管的东西

| 主机 | 未纳管内容 | 丢失后果 |
|---|---|---|
| cloud3 | `/usr/local/bin/cops-net-restrict.sh` + `/etc/systemd/system/cops-net-restrict.service`（6443/10250/19999 走 INPUT 链；3306/5432/30514/32357 走 raw PREROUTING 链 `COPS-NP-RESTRICT`） | 重建后防火墙规则全无，k3s API/kubelet/DB 端口直接对公网 |
| cloud2 | nginx `/etc/nginx/sites-enabled/*.conf`（ai / ems / ptdoc / qdrantgw / console / dataserver 6 个 vhost）；TLS 证书 `/etc/dockpanel/ssl/`（由 dockpanel 签发/续期）；dockpanel 本体（`dockpanel-api.service`、`dockpanel-agent.service`、`dockpanel-postgres` 容器、`/opt/dockpanel`） | 重建后所有 HTTPS 入口消失；dockpanel 与它的证书体系一起消失 |
| cloud1 | 整台主机都不在 `hosts.yaml`（webdav compose 在 `/opt/mystorage`；vsftpd 已停） | 重建后 webdav 消失；也没有部署目标可以承接 |

## 二、候选方案（待定，先别实现）

1. **仓库结构**：`hosts/<主机名>/{scripts/,units/,config/}`，与 `apps/` 平级；
   `hosts.yaml` 保持只描述连接信息，主机侧文件的同步由 Deploy 的一个新 job 负责。
2. **同步方式**：沿用现有「rsync 单元目录到 `/opt/cops/<unit>`」的模式，
   扩展到 `/opt/cops/hosts/<主机名>/`；systemd unit 由 CI 安装到 `/etc/systemd/system/` 并 `enable`。
3. **漂移检测**：每天 03:17 的全量重建也应覆盖主机侧 —— 否则「人工改动」只在应用层被纠正。
4. **密钥**：主机侧若需要凭据（如 dockpanel 的 DB 口令、JWT secret），沿用现有
   `/opt/cops/secrets/<unit>.env` 机制，不新增第二套。
5. **风险**：让 CI 拥有 `sudo install systemd unit` 的权限，等于扩大了 runner 的权限面 ——
   必须限定到固定目录 + 固定文件清单，不能允许任意 shell。

## 三、开始实施前必须先定的三件事

- 主机侧文件放在仓库的哪个位置（`hosts/` 还是 `environment/hosts/`）
- CI 是否有权写 `/etc/systemd/system` 并 `systemctl enable --now`（还是只同步文件、由人工启用一次）
- 每台主机要不要像单元一样声明 `DEPLOY_MODE=host`
