# 运维手册

本文覆盖等保运维管理系统的日常运维、TLS、备份恢复与安全检查。安装步骤见[一键安装](install-docker.md)。当前运行版本基线为 **1.4.10**，升级与回滚见[升级指南](upgrade.md)。

---

## 1. 目录与容器

安装完成后，默认安装目录为 `/opt/mlps-oms`，主要文件：

```text
/opt/mlps-oms/
├── docker-compose.yml   # 安装器生成
├── .env                 # 运行配置与一次性初始口令（权限 600）
├── baseline.sql.gz      # 安装时恢复的基线快照
├── data/                # 应用数据
├── uploads/             # 上传文件
├── backups/             # 备份文件
└── logs/                # 运行日志
```

默认 compose 项目名为 `drill`，容器名为 `mlps-oms-app`、`mlps-oms-mysql`；使用 `--project` 安装时，容器名为 `<项目名>-app` / `<项目名>-mysql`。

常用命令：

```bash
cd /opt/mlps-oms
docker compose ps
docker compose logs -f app
docker compose restart app
```

---

## 2. 配置与密钥

所有运行配置集中在 `.env`。以下变量必须妥善保管，**不要提交到任何仓库或工单系统**：

| 变量 | 说明 |
|---|---|
| `DB_USER` / `DB_PASSWORD` | 数据库业务账号 |
| `DB_ROOT_PASSWORD` / `MYSQL_ROOT_PASSWORD` | 数据库高权限账号（仅安装/备份使用） |
| `JWT_SECRET` / `SESSION_SECRET` | 会话与令牌密钥 |
| `BACKUP_PASSPHRASE` | 备份加密口令；遗失后旧备份无法恢复 |
| `RESTORE_PASSWORD` | 恢复操作独立口令 |

- `.env` 与备份目录应纳入密钥管理，定期离线存档。
- 更换密钥会导致现有会话失效，请在维护窗口操作。
- 任何情况下不要把 `.env`、证书私钥或备份口令放入 Git 仓库。

---

## 3. TLS

对外提供访问时必须启用 HTTPS。

**方式一：应用内 TLS**

```ini
TLS_ENABLED=true
TLS_ADDR=:8443
HTTPS_CERT_FILE=/opt/mlps-oms/tls/fullchain.pem
HTTPS_KEY_FILE=/opt/mlps-oms/tls/privkey.pem
HTTP_REDIRECT_TO_HTTPS=true
```

证书缺失时应用拒绝启动，不会静默降级为 HTTP。

**方式二：反向代理卸载（推荐）**

应用只监听 `127.0.0.1:8090`，由 Nginx/Caddy 终止 TLS。样例见：

- [deploy/linux/nginx-mlps-oms.conf](../deploy/linux/nginx-mlps-oms.conf)
- [deploy/linux/Caddyfile.example](../deploy/linux/Caddyfile.example)

启用代理后，需将代理来源地址写入 `TRUSTED_PROXIES`（支持 CIDR），并配置 `X-Forwarded-For` / `X-Forwarded-Proto` 透传，否则审计记录的是代理地址。

---

## 4. 备份

### 4.1 应用内备份

后台“备份/恢复”页面可触发整库备份与上传文件归档。备份默认使用 AES-256-GCM 加密，文件名形如 `*.sql.enc`、`*.uploads.tar.gz.enc`。

- 加密口令来自 `BACKUP_PASSPHRASE`（或只读挂载的 `BACKUP_PASSPHRASE_FILE`）。
- 未配置口令时备份接口直接拒绝，不会生成明文备份。
- 备份文件权限为 600，备份目录为 700。

### 4.2 备份策略建议

- 每日全量备份，保留 ≥ 30 天；重要变更前额外手动备份。
- 备份文件复制到独立存储（异地或离线介质），不要与数据库放在同一块磁盘。
- 定期做恢复演练，确认备份可用；未验证的备份不能视为有效备份。

### 4.3 恢复（高危）

恢复会覆盖整库并清空全部登录会话，操作前必须：

1. 停止业务写入，确认维护窗口；
2. 先做一份当前库的加密备份；
3. 使用 `RESTORE` 确认词与 `RESTORE_PASSWORD` 双重校验；
4. 恢复后检查应用健康状态与关键数据。

恢复接口仅限管理员在本机或受控运维通道操作，不要暴露到公网。

---

## 5. 审计与日志

- 审计日志采用只追加哈希链，可按需校验完整性；默认保留 365 天，可通过 `AUDIT_RETENTION_DAYS` 调整（`0` 表示不自动清理）。
- 支持将审计日志外发到 Syslog；如启用内置 Syslog 接收，请只对安全设备来源开放对应端口。
- 应用日志位于安装目录 `logs/`，容器日志可通过 `docker compose logs` 查看。
- 建议将审计日志与应用日志接入单位统一的日志平台。

---

## 6. 日常检查清单

| 周期 | 检查项 |
|---|---|
| 每日 | `docker compose ps` 全部 healthy；健康检查接口返回正常；磁盘剩余空间充足 |
| 每周 | 查看异常登录与高权限操作审计；检查备份任务是否成功 |
| 每月 | 校验备份可恢复；检查证书有效期；核对账号与权限变更 |
| 变更前 | 完成全量备份；记录当前镜像版本与 `.env` 副本；准备回滚方案 |

---

## 7. 防火墙与端口

| 端口 | 用途 | 建议 |
|---|---|---|
| 8090/tcp | 应用 HTTP | 仅对反向代理或内网开放 |
| 8443/tcp | 应用 HTTPS | 启用应用内 TLS 时开放 |
| 3306/tcp | MySQL | 仅绑定 127.0.0.1，不对外 |
| 514/udp | Syslog 接收（如启用） | 仅对安全设备来源开放 |

---

## 8. 故障处理

| 现象 | 排查方向 |
|---|---|
| 应用启动失败 | 检查 `.env` 是否缺少必填项；查看 `docker compose logs app` |
| 数据库连接失败 | 确认 MySQL 容器 healthy、`DB_*` 配置正确 |
| 页面可打开但登录失败 | 检查账号状态、口令是否已过期、时钟是否同步 |
| 上传失败 | 检查磁盘空间、`UPLOAD_MAX_MB` 与反向代理 `client_max_body_size` |
| 备份失败 | 检查 `BACKUP_PASSPHRASE`、备份目录权限与磁盘空间 |
| 恢复失败 | 确认确认词与 `RESTORE_PASSWORD`；导入失败会自动回滚 |
| Syslog 无数据 | 检查 `SIP_SYSLOG_*` 配置、防火墙与设备上报地址 |

无法定位时，收集 `docker compose ps`、`docker compose logs app`、健康检查输出与版本号后再反馈。
