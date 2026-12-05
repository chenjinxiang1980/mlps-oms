# 升级指南（容器部署）

适用于使用 Docker Compose 部署的等保运维管理系统。升级工具位于 `deploy/upgrade/`，通过目标镜像内置的迁移器完成数据库升级，**不需要源码**。

---

## 1. 升级前准备

1. 确认当前版本与部署目录：

```bash
sudo bash deploy/upgrade/upgrade.sh --status --dir /opt/mlps-oms
```

2. 完成一次全量备份，并确认备份文件可读。
3. 确认目标镜像已发布且可拉取（在线）或已导入（离线）。
4. 预留维护窗口；升级期间应用会短暂停止。

依赖：`bash`、`docker 20.10+`、`docker compose v2.20+`、`python3`、`flock`、`sha256sum`、`gzip`、`awk`。

---

## 2. 升级步骤

```bash
# 只检查并打印计划，不做任何变更
sudo bash deploy/upgrade/upgrade.sh --to <目标版本> --dry-run --dir /opt/mlps-oms

# 正式升级：备份 → 迁移 → 切换镜像 → 健康检查；失败自动回滚
sudo bash deploy/upgrade/upgrade.sh --to <目标版本> --dir /opt/mlps-oms
```

常用参数：

| 参数 | 说明 |
|---|---|
| `--dir` | 部署目录，默认 `/opt/mlps-oms` |
| `--to` | 目标版本 |
| `--from` | 当前版本探测不准时显式指定 |
| `--registry swr\|ghcr` | 显式指定镜像仓库 |
| `--offline --image-tar <文件>` | 内网离线升级 |
| `--yes` | 非交互执行 |
| `--keep-backups <数量>` | 成功备份保留份数 |
| `--recover-last` | 自动回滚失败后继续恢复 |

---

## 3. 升级过程做了什么

1. 校验版本链与目标镜像可用性；
2. 对整库做加密备份，并做恢复演练；
3. 用目标镜像内置迁移器执行数据库升级；
4. 切换应用镜像并重建容器；
5. 健康检查；失败则自动回滚到升级前状态。

运行期文件保存在部署目录下：

```text
<部署目录>/.upgrade-runs/<from>-to-<to>-<时间戳>/
<部署目录>/backups/upgrade-<from>-to-<to>-<时间戳>/
<部署目录>/logs/upgrade-<from>-to-<to>-<时间戳>.log
```

---

## 4. 回滚

升级失败时工具会自动回滚。若需人工回滚，优先使用升级前备份：

1. 停止应用；
2. 恢复升级前数据库备份与 `.env`、`docker-compose.yml` 副本；
3. 将应用镜像切回原版本；
4. 启动并做健康检查。

回滚同样属于高危操作，执行前请再次确认备份完整。

---

## 5. 离线升级

在可联网机器导出目标镜像：

```bash
docker pull swr.cn-east-3.myhuaweicloud.com/chenjinxiang/mlps-oms:<目标版本>
docker save swr.cn-east-3.myhuaweicloud.com/chenjinxiang/mlps-oms:<目标版本> | gzip -1 > mlps-oms-<目标版本>.tar.gz
```

拷贝到目标机后：

```bash
sudo bash deploy/upgrade/upgrade.sh --to <目标版本> \
  --offline --image-tar ./mlps-oms-<目标版本>.tar.gz --dir /opt/mlps-oms
```

---

## 6. 注意事项

- 不要在业务高峰期升级。
- 不要跳过 `--dry-run`，先确认版本链与备份空间。
- 升级前确认没有正在进行的表单审批、批量导出或恢复任务。
- 不要手工修改 `.env` 中的数据库口令后直接升级；如需变更，先完成升级再单独调整。
- 升级后立即验证登录、核心业务页面与健康检查。
