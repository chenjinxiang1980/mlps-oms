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
| `DB_NAME` | `drill_system` | 数据库名（历史库名，系统改名后保持不变；修改会导致找不到既有数据） |
| `DB_USER` / `DB_PASSWORD` | 无 | 业务数据库账号，禁止使用 root |
| `JWT_SECRET` | 无 | JWT 签名密钥，`openssl rand -hex 32` |
| `JWT_TTL` | `480` | 会话有效期（分钟） |
| `SESSION_SECRET` | 无 | 会话密钥，`openssl rand -hex 32` |
| `MLPS_SEAL_DEFAULT_PASSWORD` | 空 | 签章导出「系统默认口令」，仅后台选择“使用默认口令”时生效；代码不内置默认值，留空则禁用该项 |

## 登录与安全

| 变量 | 默认 | 说明 |
|---|---|---|
| `LOGIN_MAX_FAILURES` | `5` | 同一账号 + IP 连续失败锁定阈值 |
| `LOGIN_LOCK_MINUTES` | `15` | 锁定分钟数 |
| `CAPTCHA_ENABLED` | `true` | 算术 SVG 验证码开关；错误也计入锁定；生产环境强制开启，关闭仅限开发/测试 |
| `CAPTCHA_TTL_SECONDS` | `120` | 验证码有效期；0 或 >300 回落 120 |
| `RATE_LIMIT_GLOBAL` | `300` | `/api/*` 每分钟限流 |
| `RATE_LIMIT_AUTH` | `30` | 登录接口独立限流 |
| `RATE_LIMIT_CAPTCHA` | `20` | 验证码接口限流 |
| `AUDIT_RETENTION_DAYS` | `365` | 审计日志保留天数，0 = 不清理（1.2.0 起仅作提示，实际删除需额外配置，见下） |
| `AUDIT_SYSLOG_ADDR` | 空 | 审计外发 Syslog 地址，如 `10.0.0.20:514` |
| `AUDIT_SYSLOG_NET` | `udp` | Syslog 传输：`udp` / `tcp` |
| `AUDIT_FALLBACK_FILE` | `data/audit-fallback.jsonl` | 审计写库失败降级文件（权限 600） |
| `AUDIT_PRUNE_DSN` | 空 | 审计归档清理的独立高权数据库 DSN；未配置则不自动删除 |
| `AUDIT_PRUNE_APPROVED_BY` | 空 | 审计清理审批依据（审计管理员/工单号）；与 DSN 同时配置才启用 |
| `TRUSTED_PROXIES` | 空 | 反向代理网段，用于取真实客户端 IP |
| `TRUST_PROXY_FORWARDED` | `false` | 前置代理不保持源地址时，直接采信 `X-Forwarded-Proto`/`Forwarded`；仅当前置代理是唯一可达路径时启用 |
| `PROXY_TRUST_TOKEN` | 空 | 前置代理令牌：设置后转发头须带 `X-MLPS-Proxy-Token` 才采信，防绕过代理伪造 |
| `ALLOW_ORIGINS` | 空 | 默认同源；禁止 `*` |
| `EMERGENCY_ACCESS_MINUTES` | `30` | 平台管理员应急代行授权时长（5–120 分钟） |
| `MLPS_ACCOUNT_PWD_KEY` | 空 | 资产台账「账号与密码」AES-256-GCM 加密密钥（`openssl rand -base64 32`）；未配置时保存/查看密码接口直接拒绝，不降级明文 |
| `VULN_SCAN_TOKEN` | 空 | 漏洞扫描 worker 与服务端 `/api/internal/scan/*` 的内部接口令牌，两端必须一致 |

## TLS

| 变量 | 默认 | 说明 |
|---|---|---|
| `TLS_ENABLED` | `false` | 是否启用应用内 HTTPS |
| `TLS_ADDR` | `:8443` | HTTPS 监听端口 |
| `HTTPS_CERT_FILE` | 空 | 证书 PEM 全链路径 |
| `HTTPS_KEY_FILE` | 空 | 私钥 PEM 路径 |
| `HTTP_REDIRECT_TO_HTTPS` | `false` | HTTP 301 跳转到 HTTPS |
| `ALLOW_INSECURE_HTTP` | `false` | 生产环境逃生开关：证书未就绪时临时允许 HTTP 登录；会持续告警，上线后改回 `false` |
| `SECURITY_ALLOW_HTTP_CIDRS` | `192.168.0.0/16,172.18.0.0/16` | 内网明文 HTTP 登录放行网段（逗号分隔 CIDR），按真实 TCP 对端 IP 判定，不采信 XFF；空值=不放行。系统设置页同名项可覆盖 |
| `DB_SSLMODE` | `disable` | 数据库 TLS：`disable` / `require` / `verify-ca` / `verify-full` |
| `DB_SSL_CA` | 空 | 数据库 CA 文件路径（`verify-ca`/`verify-full` 使用） |
| `DB_SSL_SERVER_NAME` | 空 | 数据库证书主机名；留空时 `verify-ca` 使用 `DB_HOST` |

对外交付必须启用 TLS。证书缺失时服务直接拒绝启动，不会静默降级。1.2.0 起生产环境（`APP_ENV=production`）未启用 TLS 时登录接口返回 403；TLS 最低版本 1.2，并在 TLS 模式下发 `Strict-Transport-Security`。跨主机数据库必须使用 `verify-ca` 或 `verify-full`。

## 上传与备份

| 变量 | 默认 | 说明 |
|---|---|---|
| `UPLOAD_ROOT` | `uploads` | 上传文件目录 |
| `UPLOAD_MAX_MB` | `20` | 单文件上限 |
| `DATA_DIR` | `data` | 数据目录 |
| `BACKUP_PASSPHRASE` | 无 | 备份加密口令；未配置时备份接口拒绝执行 |
| `BACKUP_OFFSITE_DIR` | 空 | 备份完成后复制加密产物的异地目录（NAS/对象网关挂载点） |
| `RESTORE_PASSWORD` | 无 | 恢复入口独立口令；未设置时禁止恢复 |
| `RESTORE_APPROVER_OPTIONAL` | `false` | 恢复默认要求第二复核人；确无第二人时可临时置 `true`（会写审计告警） |
| `AV_SCAN_CMD` | 空 | 上传文件杀毒/沙箱命令，文件路径作为最后一个参数；非 0 退出即拒绝 |
| `UPLOAD_QUARANTINE_DIR` | `data/quarantine` | 上传隔离目录，权限 700 |

备份文件为 AES-256-GCM 分块加密（`DRLBK1`），口令丢失则备份无法恢复。

## 1.2.0 安全治理配置说明

- **审计链**：`audit_logs` 新增 `seq/prev_hash/hash/result/target/request_id`，写入由 `gp_audit_chain` 单行游标串行化。可用 `GET /api/mlps/audit/verify` 校验；外部 Syslog 建议接入独立日志服务器。
- **审计清理**：默认不删除。配置 `AUDIT_PRUNE_DSN` 与 `AUDIT_PRUNE_APPROVED_BY` 后，每 6 小时删除超过保留期的记录；应用自身数据库账号不要授予 `audit_logs` 的 DELETE 权限。
- **上传安全**：所有 multipart 上传先做扩展名/文件头 magic 校验，拒绝脚本、可执行、HTML 伪装。配置 `AV_SCAN_CMD` 后文件先落隔离目录再扫描。
- **恢复双人复核**：除 `RESTORE_PASSWORD` 外，还需另一名 `auditor` 或 `sysadmin` 账号口令，且不能是恢复发起人。
- **应急代行**：平台管理员在“应急代行”页面（`/mlps-emergency.html`）提交当前登录口令、模块与事由后获得限时授权；每次使用写审计，审计管理员需在授权结束（关闭或到期）后复核。
- **审计规则**：`settings('audit.rules')` 保存异常规则阈值（登录失败次数/窗口、非工作时段起止、批量导出、敏感查询、凭据解密、敏感路径关键字）。审计管理员可在“本系统审计 → 异常告警”或 `PUT /api/mlps/audit/rules` 调整；后台每 5 分钟扫描一次。
- **周期报告**：每天检查并自动生成上一自然月报告；已存在报告不覆盖。手动生成：`POST /api/mlps/audit/reports/generate`。
- **审计对象**：本系统操作、账号与权限变更、第三方运维（外部账号/网络准入/凭据/代录）、敏感只读（报告/统计/查询/导出）。数据库审计一体机、HIDS/NTA、HIS 药品维度防统方等需外部接入的能力见开发计划 P2/P3，不在本批硬做。

## 安全设备接入（1.4.x）

三类接入默认全部关闭；真实 token/账号只写入服务器受控 `.env` 或系统设置页（密文入库），禁止提交仓库、日志不输出。页面入口：系统设置 → 安全设备接入。采集到的告警进入「安全设备告警 / 告警聚合」页，支持批量转工单与批量加白（观察白名单）。

### 雷池 WAF（API 轮询）

| 变量 | 默认 | 说明 |
|---|---|---|
| `WAF_ENABLED` | `false` | 启用后按间隔轮询 WAF API 拉取告警/事件 |
| `WAF_API_BASE` | 空 | 如 `https://<waf-host>:9443/api` |
| `WAF_API_TOKEN` | 空 | 鉴权头 `X-SLCE-API-Token`；留空时轮询不启动 |
| `WAF_DEVICE_NAME` | `雷池WAF` | 设备显示名 |
| `WAF_INSECURE_SKIP_VERIFY` | `true` | 自签证书跳过校验；有正式 CA 时改 `false` |
| `WAF_TIMEOUT_SEC` | `15` | 请求超时 |
| `WAF_POLL_INTERVAL_SEC` | `300` | 轮询间隔（秒） |

### 深信服 SIP · Syslog 接收（推荐方式）

方向：SIP 设备主动上报 → 本平台 `514/udp`（必要时 TCP）。只接受允许来源（报文源地址 + CIDR 白名单，不采信伪造头）。

| 变量 | 默认 | 说明 |
|---|---|---|
| `SIP_SYSLOG_ENABLED` | `false` | 启用常驻 UDP/TCP Syslog 监听 |
| `SIP_SYSLOG_PROTOCOL` | `udp` | `udp` / `tcp` |
| `SIP_SYSLOG_PORT` | `514` | 监听端口 |
| `SIP_SYSLOG_BIND` | `0.0.0.0` | 绑定地址 |
| `SIP_SYSLOG_ALLOWED_SOURCES` | 空 | 逗号或换行分隔的 IP/CIDR；为空不接收任何报文 |
| `SIP_SYSLOG_DEVICE_NAME` | `深信服SIP（态势感知）` | 设备显示名 |
| `SIP_SYSLOG_ALERT_MODE` | `observe` | `observe`=只记录不建单；`ticket`=按共享阈值自动建单 |

### 深信服 SIP-Logger 日志审计（API 拉取）

方向：平台主动调用 SIP-Logger 认证接口取 token，再经 `Sangfor-Token` 访问 API 端口 8090 拉取审计告警。需放通「本平台 → 设备:443、设备:8090」。

| 变量 | 默认 | 说明 |
|---|---|---|
| `SIP_LOGGER_ENABLED` | `false` | 启用拉取调度 |
| `SIP_LOGGER_BASE_URL` | 空 | 认证地址，如 `https://<logger-host>` |
| `SIP_LOGGER_API_PORT` | `8090` | 系统接口端口 |
| `SIP_LOGGER_PLATFORM_ID` / `SIP_LOGGER_PASSWORD` | 空 | 设备凭据（密码 RSA 加密上送，`SIP_LOGGER_RSA_PADDING` 默认 `pkcs1v15`，可 `oaep`） |
| `SIP_LOGGER_POLL_INTERVAL_SEC` | `300` | 轮询间隔；失败指数退避（`SIP_LOGGER_BACKOFF_BASE_SEC`=60，上限 `SIP_LOGGER_MAX_BACKOFF_SEC`=1800），连续失败 `SIP_LOGGER_FAIL_ALERT_THRESHOLD`=3 次发站内告警 |
| `SIP_LOGGER_TIME_RANGE` | `last7d` | 拉取时间范围，配合平台去重水位 |
| `SIP_LOGGER_TOKEN_TTL_SEC` / `SIP_LOGGER_TOKEN_REFRESH_AHEAD_SEC` | `604800` / `43200` | 7 天 token，提前 12 小时续期 |
| `SIP_LOGGER_ALERT_MODE` | `observe` | `observe` / `ticket` |

### 深信服 SIP 主动拉取（已停用，兼容保留）

改用 Syslog 接收后不再启动拉取调度；`SIP_ENABLED`、`SIP_API_BASE`、`SIP_API_USERNAME/PASSWORD`、`SIP_PLATFORM_NAME`、`SIP_PAGE_SIZE` 等配置仅为兼容保留，勿在新部署中启用。

## 大屏

| 变量 | 默认 | 说明 |
|---|---|---|
| `SCREEN_PUBLIC_VIEW` | `true` | 大屏匿名只读；关闭会导致大屏打不开。需要收口请在外层防火墙/反代限制来源 IP |

## 版本

镜像 tag 与仓库根目录 `VERSION` 一致。升级时由 `deploy/upgrade/upgrade.sh --to <版本>` 控制，不要手工改镜像 tag。

页面底部等 `data-brand="version"` 位置显示的是**运行时版本**：前端优先读 `/api/health` 返回的 `version`，取不到才回退系统设置里的 `brand_version`。因此补丁版本不需要靠新增数据库迁移推进 `settings.brand_version`；改动 `public/` 下含内联脚本的文件后，CSP 哈希在服务启动时重算，需重启容器（或重建镜像）才生效。
