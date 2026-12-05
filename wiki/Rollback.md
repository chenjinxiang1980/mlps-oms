# 回滚

## 1. 原则

- 1.3.6 从 1.2.0 升级携带 10 条含 DDL 的迁移，迁移执行后**不能**仅把镜像 tag 改回旧版本完成回滚。
- 唯一可靠的回滚方式是：还原升级前 `compose.bak` + 恢复升级前整库备份。
- 升级工具在迁移、镜像切换或健康检查失败时会自动回滚；人工回滚用于自动回滚失败或需要主动回到旧版本的场景。

## 2. 自动回滚

升级失败时，`deploy/upgrade/upgrade.sh` 自动执行：

1. 停止新版本 app 容器；
2. 用备份目录中的 `compose.bak` 还原 `docker-compose.yml` 的镜像引用；
3. 整库恢复 `db.sql.gz`；
4. 启动旧版本 app；
5. 校验旧版本 `/api/health` 与迁移记录。

日志与备份路径：

```text
<部署目录>/backups/upgrade-<from>-to-1.3.6-<时间戳>/
<部署目录>/logs/upgrade-<from>-to-1.3.6-<时间戳>.log
```

## 3. 人工回滚步骤

从升级日志中确认 `BACKUP_DIR` 的实际路径后执行：

```bash
BACKUP_DIR=/opt/mlps-oms/backups/upgrade-1.2.0-to-1.3.6-<时间戳>

# 1) 停新版本
cd /opt/mlps-oms
docker compose stop app

# 2) 还原 compose 中的镜像引用
cp -p "$BACKUP_DIR/compose.bak" /opt/mlps-oms/docker-compose.yml

# 3) 整库恢复（会覆盖当前库，备份之后写入的数据将丢失）
docker cp "$BACKUP_DIR/db.sql.gz" mlps-oms-mysql:/tmp/restore.sql.gz
docker exec mlps-oms-mysql sh -c 'gunzip -c /tmp/restore.sql.gz | mysql -uroot -p "$DB_NAME"'

# 4) 启动旧版本
docker compose up -d --no-deps app

# 5) 校验
docker exec mlps-oms-app wget -qO- http://127.0.0.1:8090/api/health
```

- 容器名以实际 compose 项目名为准（默认 `mlps-oms-app` / `mlps-oms-mysql`）。
- 恢复使用 `.env` 中的数据库账号；不要把口令写入脚本或工单。
- 恢复后所有用户需重新登录。

## 4. 回滚后检查

- `/api/health` 返回升级前版本；
- 容器全部 healthy；
- 登录、关键台账、上传附件可访问；
- 如回滚前已产生新业务数据，确认是否在备份时点之后，必要时从业务侧补录。

## 5. 注意事项

- 回滚前先校验备份：`cd "$BACKUP_DIR" && sha256sum -c SHA256SUMS`。
- 不要同时运行两个 MySQL 容器指向同一数据卷。
- 保留旧版本镜像，不要执行 `docker image prune` 清理到只剩新版本。
- 仅应用层回退（不改库）只适用于未执行 DDL 的场景；1.3.6 升级不适用。
