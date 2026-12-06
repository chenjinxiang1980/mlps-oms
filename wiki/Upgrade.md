# 升级

容器部署统一使用 `deploy/upgrade/upgrade.sh`。升级流程：**自动备份 → 数据库迁移 → 切换镜像 → 重建 app → 健康校验**；失败自动回滚。当前目标版本 **1.4.5**。

## 查看状态与预演

```bash
sudo bash deploy/upgrade/upgrade.sh --status --dir /opt/mlps-oms
sudo bash deploy/upgrade/upgrade.sh --to 1.4.5 --dry-run --dir /opt/mlps-oms
```

## 执行升级

```bash
sudo bash deploy/upgrade/upgrade.sh --to 1.4.5 --dir /opt/mlps-oms
```

常用参数：

| 参数 | 说明 |
|---|---|
| `--dir` | 部署目录，默认 `/opt/mlps-oms` |
| `--to` | 目标版本，当前为 `1.4.5` |
| `--from` | 当前版本探测不准时显式指定 |
| `--registry swr` | 使用华为云 SWR |
| `--offline --image-tar <文件>` | 内网离线升级 |
| `--yes` | 非交互执行 |
| `--keep-backups <数量>` | 成功备份保留份数 |

## 1.4.5 升级要点

- 版本链：`1.3.6 → 1.4.5`，携带 `0254`–`0259` 共 6 条数据库迁移（含 DDL）。
- 升级顺序为**先迁移、再启动**：备份与恢复演练 → 目标镜像迁移器执行数据库升级 → 切换镜像并重建应用 → 健康检查。
- 迁移、镜像切换或健康检查失败时自动回滚；健康检查必须返回 `"version":"1.4.5"`。
- 1.4.5 已包含 1.4.x 的告警聚合、工单筛选、预算数量与连续签署合规提示等能力，无需逐个小版本升级。
- 升级前请确认：
  - 生产环境已配置 TLS，或明确设置 `ALLOW_INSECURE_HTTP=true`；
  - 已规划审计日志外发/归档与恢复第二复核人；
  - 没有正在进行的表单审批、批量导出或恢复任务。

## 备份、日志与回滚路径

```text
<部署目录>/backups/upgrade-<from>-to-1.4.5-<时间戳>/
  ├── db.sql.gz          # 升级前整库加密备份
  ├── compose.bak        # 升级前 compose（镜像引用）
  └── SHA256SUMS         # 备份校验

<部署目录>/.upgrade-runs/<from>-to-1.4.5-<时间戳>/   # 运行状态
<部署目录>/logs/upgrade-<from>-to-1.4.5-<时间戳>.log # 升级日志
```

- 升级前会自动生成整库备份并做恢复演练，备份不可用则中止，不做任何变更。
- 失败自动回滚：停止新容器 → 还原 `compose.bak` → 整库恢复 → 启动旧版 → 校验旧版本与迁移数。
- 自动回滚失败时，日志会打印备份目录与手工恢复命令，详见[回滚](Rollback)。

## 离线升级

```bash
# 在可联网机器导出
docker pull swr.cn-east-3.myhuaweicloud.com/chenjinxiang/mlps-oms:1.4.5
# 或 GHCR：docker pull ghcr.io/chenjinxiang1980/mlps-oms:1.4.5
docker save swr.cn-east-3.myhuaweicloud.com/chenjinxiang/mlps-oms:1.4.5 \
  | gzip -1 > mlps-oms-1.4.5.tar.gz

# 目标机执行
sudo bash deploy/upgrade/upgrade.sh --to 1.4.5 \
  --offline --image-tar ./mlps-oms-1.4.5.tar.gz --dir /opt/mlps-oms
```

## 升级后检查

```bash
curl -fsS http://127.0.0.1:8090/api/health      # version 必须为 1.4.5
docker compose -f /opt/mlps-oms/docker-compose.yml ps
```

确认容器全部 healthy、登录正常、关键台账可访问。1.4.5 含 DDL 迁移，**不能**仅回退镜像 tag；回滚必须使用升级前整库备份。
