# 配置项

配置来源为安装目录下的 `.env`（权限 600）。修改后需重启应用容器：

```bash
cd /opt/mlps-oms
docker compose --env-file .env up -d --force-recreate app
```

## 基础

| 变量 | 默认 | 说明 |
|---|---|---|
| `APP_ENV` | `production` | 运行环境 |
| `HTTP_ADDR` | `0.0.0.0:8090` | HTTP 监听地址 |
| `PUBLIC_BASE_URL` | 空 | 对外访问地址，用于链接生成 |
| `DB_HOST` / `DB_PORT` | `127.0.0.1` / `3306` | 数据库地址 |
| `DB_NAME` | `drill_system` | 数据库名（历史库名，保持不变） |
| `DB_USER` / `DB_PASSWORD` | 无 | 业务数据库账号，禁止使用 root |
| `JWT_SECRET` | 无 | JWT 签名密钥，`openssl rand -hex 32` |
| `JWT_TTL` | `480` | 会话有效期（分钟） |
| `SESSION_SECRET` | 无 | 会话密钥，`openssl rand -hex 32` |
| `MLPS_SEAL_DEFAULT_PASSWORD` | 空 | 签章导出“系统默认口令”，留空则禁用 |

## 登录与安全

| 变量 | 默认 | 说明 |
|---|---|---|
| `LOGIN_MAX_FAILURES` | `5` | 同一账号 + IP 连续失败锁定阈值 |
| `LOGIN_LOCK_MINUTES` | `15` | 锁定分钟数 |
| `CAPTCHA_ENABLED` | `true` | 算术 SVG 验证码开关；错误计入锁定；生产环境强制开启 |
| `CAPTCHA_TTL_SECONDS` | `120` | 验证码有效期；0 或 >300 回落 120 |
| `RATE_LIMIT_GLOBAL` | `300` | `/api/*` 每分钟限流 |
| `RATE_LIMIT_AUTH` | `30` | 登录接口独立限流 |
| `RATE_LIMIT_CAPTCHA` | `20` | 验证码接口限流 |
| `AUDIT_RETENTION_DAYS` | `365` | 审计日志保留天数，0 = 不清理 |
| `AUDIT_SYSLOG_ADDR` | 空 | 审计外发 Syslog 地址，如 `log-server:514` |
| `AUDIT_SYSLOG_NET` | `udp` | Syslog 传输：`udp` / `tcp` |
| `AUDIT_FALLBACK_FILE` | `data/audit-fallback.jsonl` | 审计写库失败降级文件（权限 600） |
| `AUDIT_PRUNE_DSN` | 空 | 审计归档清理的独立高权数据库 DSN；未配置则不自动删除 |
| `AUDIT_PRUNE_APPROVED_BY` | 空 | 审计清理审批依据；与 DSN 同时配置才启用 |
| `TRUSTED_PROXIES` | 空 | 反向代理网段，用于取真实客户端 IP |
| `ALLOW_ORIGINS` | 空 | 默认同源；禁止 `*` |
| `EMERGENCY_ACCESS_MINUTES` | `30` | 平台管理员应急代行授权时长（5–120 分钟） |

## TLS

| 变量 | 默认 | 说明 |
|---|---|---|
| `TLS_ENABLED` | `false` | 是否启用应用内 HTTPS |
| `TLS_ADDR` | `:8443` | HTTPS 监听端口 |
| `HTTPS_CERT_FILE` | 空 | 证书 PEM 全链路径 |
| `HTTPS_KEY_FILE` | 空 | 私钥 PEM 路径 |
| `HTTP_REDIRECT_TO_HTTPS` | `false` | HTTP 301 跳转到 HTTPS |
| `ALLOW_INSECURE_HTTP` | `false` | 生产环境逃生开关：证书未就绪时临时允许 HTTP 登录；会持续告警，上线后改回 `false` |
| `SECURITY_ALLOW_HTTP_CIDRS` | 内网网段 | 内网明文 HTTP 登录放行网段（逗号分隔 CIDR），按真实 TCP 对端 IP 判定，不采信 XFF；空值=不放行 |
| `DB_SSLMODE` | `disable` | 数据库 TLS：`disable` / `require` / `verify-ca` / `verify-full` |
| `DB_SSL_CA` | 空 | 数据库 CA 文件路径（`verify-ca`/`verify-full` 使用） |
| `DB_SSL_SERVER_NAME` | 空 | 数据库证书主机名；留空时 `verify-ca` 使用 `DB_HOST` |

对外交付必须启用 TLS。证书缺失时服务拒绝启动，不会静默降级。生产环境（`APP_ENV=production`）未启用 TLS 时登录接口返回 403；TLS 最低版本 1.2，并下发 HSTS。跨主机数据库必须使用 `verify-ca` 或 `verify-full`。

## 上传与备份

| 变量 | 默认 | 说明 |
|---|---|---|
| `UPLOAD_ROOT` | `uploads` | 上传文件目录 |
| `UPLOAD_MAX_MB` | `20` | 单文件上限 |
| `DATA_DIR` | `data` | 数据目录 |
| `BACKUP_PASSPHRASE` | 无 | 备份加密口令；未配置时备份接口拒绝执行 |
| `BACKUP_OFFSITE_DIR` | 空 | 备份完成后复制加密产物的异地目录 |
| `RESTORE_PASSWORD` | 无 | 恢复入口独立口令；未设置时禁止恢复 |
| `RESTORE_APPROVER_OPTIONAL` | `false` | 恢复默认要求第二复核人；确无第二人时可临时置 `true`（会写审计告警） |
| `AV_SCAN_CMD` | 空 | 上传文件杀毒/沙箱命令；非 0 退出即拒绝 |
| `UPLOAD_QUARANTINE_DIR` | `data/quarantine` | 上传隔离目录，权限 700 |

备份文件为 AES-256-GCM 分块加密，口令丢失则备份无法恢复。

## 1.2.0 起的安全治理配置

- **审计链**：审计日志只追加并带哈希链，可用 `GET /api/mlps/audit/verify` 校验；外部 Syslog 建议接入独立日志服务器。
- **审计清理**：默认不删除；配置 `AUDIT_PRUNE_DSN` 与 `AUDIT_PRUNE_APPROVED_BY` 后按保留期归档清理，应用账号不应持有审计表删除权限。
- **上传安全**：所有上传先做扩展名与文件头校验，拒绝脚本、可执行、HTML 伪装；配置 `AV_SCAN_CMD` 后文件先落隔离目录再扫描。
- **恢复双人复核**：除 `RESTORE_PASSWORD` 外，还需另一名 `auditor` 或 `sysadmin` 账号口令，且不能是恢复发起人。
- **应急代行**：平台管理员在“应急代行”页面（`/mlps-emergency.html`）提交当前登录口令、模块与事由后获得限时授权；每次使用写审计，审计管理员需在授权结束或到期后复核。
- **审计规则与报告**：异常规则（登录失败、非工作时段高权、批量导出、敏感查询、凭据解密）由审计管理员维护；按月自动生成审计报告，已生成报告不覆盖。

## 大屏

| 变量 | 默认 | 说明 |
|---|---|---|
| `SCREEN_PUBLIC_VIEW` | `true` | 大屏匿名只读；关闭会导致大屏打不开。需要收口请在外层防火墙/反代限制来源 IP |

## 版本

当前版本 **1.3.6**。升级时由 `deploy/upgrade/upgrade.sh --to 1.3.6` 控制，不要手工修改镜像 tag。页面底部版本号优先读取 `/api/health`，以健康检查返回为准。
