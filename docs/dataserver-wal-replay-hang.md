# dataserver 启动卡在 WAL 回放（cloud3 事故手册）

2026-11-07 实际发生的一次故障与处置，按顺序记录，便于复发时直接照做。

## 一、症状

- `kubectl get pods -n vectorman`：`dataserver` 常年 `0/1 Running`，`RESTARTS` 每到 4 小时涨 1。
- `kubectl describe pod`：`Startup probe failed: ... connect: connection refused` 刷满事件；上一次容器 `Exit Code 137`、存活时间正好等于 startupProbe 预算（1440 × 10s = 4h）。
- `kubectl logs deploy/dataserver` **完全为空**（这个二进制在启动卡住阶段不写 stdout，日志为空本身就是症状，不是日志被吞）。
- `kubectl top pod`：`dataserver` 稳定烧 ~1.3 core，内存 1.6 GiB（远低于 6Gi 上限，所以**不是 OOM**）。
- 每次重启都从最老的 WAL 段重新回放，于是永远死在「回放没做完就被探针杀掉」的循环里。

## 二、怎么定位（不用进容器，镜像里没有 shell）

镜像里没有 `sh`，`kubectl exec` 用不了。从主机侧看容器进程：

```sh
# 1. 找到容器与 PID
sudo crictl ps | grep dataserver
sudo crictl inspect <container-id> | grep -A2 '"pid"'   # 取 info.pid

# 2. 它在读什么（rchar 增长 = 在读文件；pos 增长极慢 = 回放慢，不是死锁）
sudo cat /proc/<pid>/io
sudo ls -l /proc/<pid>/fd | grep -E 'wal|lane|redb'
sudo cat /proc/<pid>/fdinfo/<n>      # pos 位置

# 3. 哪个线程在烧 CPU
for t in $(sudo ls /proc/<pid>/task); do echo "$t $(sudo cat /proc/<pid>/task/$t/comm) $(sudo awk '{print $3}' /proc/<pid>/task/$t/stat)"; done

# 4. 调用栈（perf 可用，符号没 strip）
sudo perf record -F 199 -g -p <pid> -o /tmp/perf.data -- sleep 8
sudo perf report -i /tmp/perf.data --stdio --no-children | head
```

本次实测栈：主线程 73% 在
`tsink::engine::storage_engine::core_impl::write_visibility::SeriesTimestampWriteContext::note_series_timestamps`，
WAL 段读指针推进 **≈4.4 KB/s**（45 秒走 196 KB），`wal-0000000000000007.log` 67 MB 一天都读不完。

## 三、根因（tsink 侧）

`note_series_timestamps` 每处理一个批次都要调
`with_visibility_state_memory_delta`，它在改动前后各**全量遍历** `series_visibility_summaries`
和两个 `series_visible_*_timestamps` HashMap 来算内存增量 → 单次成本 O(系列数)。
回放按点/小批次走，于是整体 O(点数 × 系列数)，数据量越大越慢，最终远超 startupProbe 预算。

顺带发现：`lane_numeric` 的 L2 段已涨到 **7016 个**（每段 ~50KB，从不合并），启动时逐段
`sort_persisted_chunk_refs` 也要几分钟 —— 这是次要耗时，不是主因（去掉 WAL 后 4–5 分钟可起）。

已确认与版本无关：`abrance/tsink` 的 `master`（277e744）里 `write_visibility.rs` 与 vectorman
钉住的 `3b887ae` 完全相同，上游没修。

## 四、现场处置（本次实际做过，可复用）

前置判断：**WAL 里的数据是否已经落段**。看 `ts/lane_*/segments` 里 `manifest.bin` 的最新 mtime，
与 `ts/wal/` 里各段 mtime 对比。本次段文件写到 `11-06 08:11`，WAL 最后写入也是 `11-06 08:11`
→ WAL 内容已全部落到段里，隔离 WAL 最多丢最后几分钟的尾部点。

```sh
# 1. 先停掉 4 小时一杀的重启循环（可逆）
kubectl scale deploy/dataserver -n vectorman --replicas=0

# 2. 把 WAL 挪走当备份（不要删，留着以后修好代码可以回放）
D=/opt/vectorman-k8s/dataserver/ts
sudo mv $D/wal $D/wal.quarantine-$(date +%Y%m%d)

# 3. 拉回 1 副本，4–5 分钟自愈
kubectl scale deploy/dataserver -n vectorman --replicas=1
kubectl get pods -n vectorman -l app=dataserver -w
```

验证（三个域名都应是 200）：

```sh
for u in https://vectorman.xiaoyxq.top/health https://dataserver.xiaoyxq.top/health https://console.xiaoyxq.top/; do
  curl -s -o /dev/null -w "$u %{http_code}\n" "$u"
done
```

## 五、会复发，别当一次性事故

WAL 是「重启时回放」的设计，正常一天涨 ~64 MB。**只要 WAL 非空，重启就可能再次卡住。**
临时缓解只能缩短回放窗口，不能根治：

- 现状 `ts_wal_size_limit_bytes = 256 MB`，单段 64 MB 轮转 → 最坏回放 256 MB。
- 根治：在 tsink fork 里把可见性状态的内存记账改成增量（维护一个 AtomicU64，而不是每次全量遍历），
  然后 vectorman bump tsink rev → 打 tag 发镜像 → 本仓库 `apps/vectorman/.env` bump `VECTORMAN_IMAGE_TAG`。
- 另一个独立问题：L2 段数只增不减（7016 个），需要让 compaction 收敛 L2，否则启动时间持续线性增长。

## 六、本次相关事实（备查）

- 生效镜像：`ghcr.io/abrance/vectorman-server:v1.3.13-56b1513`
- WAL 备份位置：`cloud3:/opt/vectorman-k8s/dataserver/ts/wal.quarantine-20261107`（254 MB，4 段）
- 线上 deployment 曾被手工 patch 到 `memory: 6Gi` / `startupProbe.failureThreshold: 1440`，
  与仓库里的 `MEM_LIMIT_DATASERVER=3Gi` / `failureThreshold: 120` 不一致（下次 CI 部署会覆盖回仓库值）。
