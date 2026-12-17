# 升级指南（容器部署）

适用于使用 Docker Compose 部署的等保运维管理系统。升级工具位于 `deploy/upgrade/`，通过目标镜像内置的迁移器完成数据库升级，**不需要源码**。当前目标版本 **1.5.0**。

---

## 1. 升级前准备

1. 确认当前版本与部署目录：

```bash
sudo bash deploy/upgrade/upgrade.sh --status --dir /opt/mlps-oms
```

2. 完成一次全量备份，并确认备份文件可读（升级工具也会在迁移前自动备份）。
3. 确认目标镜像 `swr.cn-east-3.myhuaweicloud.com/chenjinxiang/mlps-oms:1.5.0` 或 `ghcr.io/chenjinxiang1980/mlps-oms:1.5.0` 已发布且可拉取（在线），或已导入（离线）。
4. 预留维护窗口；升级期间应用会短暂停止。

依赖：`bash`、`docker 20.10+`、`docker compose v2.20+`、`python3`、`flock`、`sha256sum`、`gzip`、`awk`。

---

## 2. 升级步骤

```bash
# 只检查并打印计划，不做任何变更
sudo bash deploy/upgrade/upgrade.sh --to 1.5.0 --dry-run --dir /opt/mlps-oms

# 正式升级：备份 → 迁移 → 切换镜像 → 健康检查；失败自动回滚
sudo bash deploy/upgrade/upgrade.sh --to 1.5.0 --dir /opt/mlps-oms
```

常用参数：

| 参数 | 说明 |
|---|---|
| `--dir` | 部署目录，默认 `/opt/mlps-oms` |
| `--to` | 目标版本，当前为 `1.5.0` |
| `--from` | 当前版本探测不准时显式指定 |
| `--registry swr` | 显式指定华为云 SWR |
| `--offline --image-tar <文件>` | 内网离线升级 |
| `--yes` | 非交互执行 |
| `--keep-backups <数量>` | 成功备份保留份数 |
| `--recover-last` | 自动回滚失败后继续恢复 |

---

## 3. 升级过程做了什么

1. 校验版本链与目标镜像可用性（公开链 `1.4.10 → 1.5.0`，携带 `0264`–`0267` 共 4 条迁移，含 DDL；工具按 manifest 中各版本的 `previous` 逐段串联，从更老版本升级时会依次经过中间公开版本）；
2. 对整库做加密备份，并做恢复演练与 SHA256 校验；
3. 用目标镜像内置迁移器执行数据库升级（先迁移）；
4. 迁移成功后切换应用镜像并重建容器（后启动）；
5. 健康检查 `/api/health` 必须返回 `1.5.0`，并校验迁移记录；失败则自动回滚到升级前状态。

运行期文件保存在部署目录下：

```text
<部署目录>/.upgrade-runs/<from>-to-<to>-<时间戳>/       # 运行状态与阶段标记
<部署目录>/backups/upgrade-<from>-to-<to>-<时间戳>/     # db.sql.gz、compose.bak、SHA256SUMS
<部署目录>/logs/upgrade-<from>-to-<to>-<时间戳>.log     # 升级日志
```

> 备份目录中的 `compose.bak` 保存升级前的镜像引用，是回滚时恢复 compose 的依据。

---

## 4. 回滚

升级失败时工具会自动回滚：停止新容器 → 还原 `compose.bak` → 整库恢复升级前备份 → 启动旧版 → 校验旧版本与迁移数。

自动回滚失败时，日志会打印备份目录与手工步骤，按顺序执行：

```bash
# 变量按日志中的实际路径替换
BACKUP_DIR=/opt/mlps-oms/backups/upgrade-<from>-to-1.5.0-<时间戳>

# 1) 还原 compose 镜像行
cp -p "$BACKUP_DIR/compose.bak" /opt/mlps-oms/docker-compose.yml

# 2) 整库恢复（会覆盖当前库，备份之后的数据将丢失）
docker cp "$BACKUP_DIR/db.sql.gz" mlps-oms-mysql:/tmp/restore.sql.gz
docker exec mlps-oms-mysql sh -c 'gunzip -c /tmp/restore.sql.gz | mysql -uroot -p "$DB_NAME"'

# 3) 启动旧版并校验
cd /opt/mlps-oms && docker compose up -d --no-deps app
docker exec mlps-oms-app wget -qO- http://127.0.0.1:8090/api/health
```

回滚同样属于高危操作，执行前请确认备份完整；恢复会覆盖备份之后写入的业务数据。

---

## 5. 离线升级

在可联网机器导出 1.5.0 镜像：

```bash
docker pull swr.cn-east-3.myhuaweicloud.com/chenjinxiang/mlps-oms:1.5.0
# 或 GHCR：docker pull ghcr.io/chenjinxiang1980/mlps-oms:1.5.0
docker save swr.cn-east-3.myhuaweicloud.com/chenjinxiang/mlps-oms:1.5.0 \
  | gzip -1 > mlps-oms-1.5.0.tar.gz
```

拷贝到目标机后：

```bash
sudo bash deploy/upgrade/upgrade.sh --to 1.5.0 \
  --offline --image-tar ./mlps-oms-1.5.0.tar.gz --dir /opt/mlps-oms
```

---

## 6. 注意事项

- 不要在业务高峰期升级。
- 不要跳过 `--dry-run`，先确认版本链与备份空间。
- 升级前确认没有正在进行的表单审批、批量导出或恢复任务。
- 1.5.0 携带 `0264`–`0267` 共 4 条含 DDL 的迁移（采购物资字典、采购全流程平台（原项目全流程工作台）重建、导调对话来源列、需求工单明细），**不能**仅把镜像 tag 改回旧版本作为回滚；必须使用升级前整库备份。
- 升级后立即验证登录、核心业务页面与健康检查。
