# 一键升级（速查）

完整说明见 [docs/upgrade.md](../../docs/upgrade.md)。

## 三条命令

```bash
sudo ./deploy/upgrade/upgrade.sh --status --dir /opt/mlps-oms
sudo ./deploy/upgrade/upgrade.sh --to 1.3.6 --dry-run --dir /opt/mlps-oms
sudo ./deploy/upgrade/upgrade.sh --to 1.3.6 --dir /opt/mlps-oms
```

## 目录与文件

```text
upgrade.sh              主入口（纯 bash）
manifest.json           版本清单
archive/                旧版本清单归档（仅追溯用）
lib/00-common.sh        日志、出错、锁、状态文件、脱敏
lib/10-manifest.sh      清单读取与版本链校验
lib/20-backup.sh        整库备份、恢复演练、保留策略
lib/30-migrate.sh       用目标镜像的一次性容器执行数据库升级
lib/40-compose.sh       compose 解析、镜像改写、重建应用、健康检查
lib/50-rollback.sh      自动回滚
```

运行期文件写入部署目录，不写仓库：

```text
<部署目录>/.upgrade.lock
<部署目录>/.upgrade-runs/<from>-to-<to>-<时间戳>/
<部署目录>/backups/upgrade-<from>-to-<to>-<时间戳>/
<部署目录>/logs/upgrade-<from>-to-<to>-<时间戳>.log
```

升级前自动生成整库加密备份并做恢复演练，备份目录同时保留 `compose.bak`、`SHA256SUMS` 与运行状态；迁移、镜像切换或健康检查失败时自动回滚到升级前镜像与备份。手工回滚步骤见 [docs/upgrade.md](../../docs/upgrade.md) 第 4 节。

## 依赖

`bash`、`docker 20.10+`、`docker compose v2.20+`、`python3`、`flock`、`sha256sum`、`gzip`、`awk`。

`.env` 中必须有 `DB_NAME`、`DB_USER`、`DB_PASSWORD`、`DB_ROOT_PASSWORD`（或 `MYSQL_ROOT_PASSWORD`）。

## 退出码

| 码 | 含义 |
|---|---|
| 0 | 成功 / 已是目标版本 / dry-run 通过 |
| 10 | 前置检查失败 |
| 11 | 版本链不完整或目标版本无效 |
| 12 | 磁盘不足 |
| 13 | 备份或备份校验失败 |
| 14 | 升级失败，已回滚 |
| 15 | 健康检查超时，已回滚 |
| 20 | 自动回滚失败，需人工处理 |
| 30 | 已有升级在运行（锁冲突） |
| 40 | 镜像缺失 / 拉取失败 / 摘要不符 |
