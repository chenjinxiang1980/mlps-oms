# 常见问题

## 安装时报“已存在安装目录”

说明本机已经安装过，或上次安装未完成。安装器不会覆盖数据。

```bash
# A. 删除重装（会删除容器与数据卷，输入 DELETE 确认）
sudo bash install.sh --reinstall

# B. 保留数据升级
sudo bash deploy/upgrade/upgrade.sh --to <目标版本>
```

不要直接 `rm -rf /opt/mlps-oms` 后重装：旧 MySQL 数据卷还在，旧库口令与新 `.env` 不一致，会出现“装完却登不上”。

## 装完登录提示账号或密码错误

1. 确认使用的是安装结束打印的 `admin` / `platformadmin` 初始口令；
2. 口令在 `/opt/mlps-oms/.env`（权限 600），字段为 `ADMIN_INIT_PASSWORD` / `PLATFORMADMIN_INIT_PASSWORD`；
3. 若字段已为空，说明首次登录已改密，原初始口令失效；
4. 若确实遗忘，走“重置管理员口令”流程（见下方）。

## 忘记管理员口令

在服务器上使用数据库工具重置，或联系交付人员按 `docs/security-guide.md` 的流程处理。重置属于敏感操作，必须留审计记录。

## 验证码看不清 / 输入总错

- 验证码为算术题，结果范围 0–98；
- 验证码错误也计入登录锁定，阈值是密码阈值的 2 倍；
- 连续失败会触发“账号 + IP”锁定，默认 5 次 / 15 分钟；
- 锁定状态保存在内存，重启应用容器后清零。

## 1.2.0 升级后登录返回 403「生产环境必须通过 HTTPS 登录」

1.2.0 起生产环境（`APP_ENV=production`）未启用 TLS 时拒绝明文 HTTP 登录。请配置 `TLS_ENABLED=true` 与证书；证书尚未就绪时可临时设置 `ALLOW_INSECURE_HTTP=true` 逃生，并尽快改回。

## 平台管理员看不到审计日志 / 不能审批网络准入

这是 B4 三权分立的预期行为。平台管理员默认不授审计读、不可解密凭据、不可无条件代行审批。进入 `/mlps-emergency.html`，选择模块、填写事由并重新输入登录口令，获得默认 30 分钟的限时授权；使用会写审计，审计管理员需在授权结束或到期后复核。

## 恢复时提示需要第二复核人

1.2.0 起恢复默认要求另一名 `auditor` 或 `sysadmin` 账号与口令，且不能是恢复发起人。确无第二人时可临时设置 `RESTORE_APPROVER_OPTIONAL=true`，放行会写审计告警。

## 审计日志为什么没有自动清理

1.2.0 起默认不自动删除审计。`AUDIT_RETENTION_DAYS` 仅作提示；确需归档清理时必须配置独立高权账号 `AUDIT_PRUNE_DSN` 与审批依据 `AUDIT_PRUNE_APPROVED_BY`，应用账号不应持有 `audit_logs` 的 DELETE。

## 安全设备告警页面一直没有数据

1. 确认接入开关：雷池 WAF 看 `WAF_ENABLED` + `WAF_API_TOKEN`；Syslog 接收看 `SIP_SYSLOG_ENABLED` + `SIP_SYSLOG_ALLOWED_SOURCES`；日志审计看 `SIP_LOGGER_*`。默认全部关闭；
2. Syslog 方式只接受**允许来源列表内**（报文真实源地址 + CIDR）的上报，`SIP_SYSLOG_ALLOWED_SOURCES` 为空时一条都不收；SIP-Logger 方式需放通「本平台 → 设备:443、设备:8090」；
3. 看应用日志确认调度是否在跑：`docker logs mlps-oms-app | grep -iE "waf|syslog|sip"`；
4. 单设备联调可用一次性命令：`sip-poll-once` / `sip-logger-poll-once`（`server/cmd/` 下）；
5. 告警进入聚合视图属正常（IP 索引去重）；误报可批量加白（观察白名单）。配置详见[配置项](Configuration)「安全设备接入」节。

## 大屏打不开

- `SCREEN_PUBLIC_VIEW` 必须保持 `true`；
- 大屏是匿名只读页面，不要通过关闭该开关来“收口”；
- 需要限制来源时，在 firewalld / 反向代理层限制 IP。

## 端口被占用

```bash
sudo bash install.sh --port 18090 --mysql-port 13306
```

安装前可用 `ss -lnt | grep 8090` 检查。

## 镜像拉取失败

- 国内网络优先使用 `--image-source swr`；
- 国外网络使用 `--image-source ghcr`；
- 完全无外网时，把镜像 tar 与 `install.sh` 放同一目录，用 `--mode offline` 安装。

## 修改了前端页面但不生效

前端静态资源已打进镜像。修改 `public/` 后需要重新构建镜像并重启容器，单独替换容器内文件在重建后会被覆盖。

## 升级失败

升级工具失败会自动回滚。若需人工处理：

1. `sudo bash deploy/upgrade/upgrade.sh --status` 查看状态；
2. 查看升级日志与容器日志 `docker logs <项目名>-app`（默认项目为 `mlps-oms-app`）；
3. 含 DDL 的迁移只能整库恢复到升级前备份；
4. 恢复前确认 `BACKUP_PASSPHRASE` / `RESTORE_PASSWORD` 可用。

## 备份文件能不能只拷文件

不能。备份为 AES-256-GCM 加密，恢复必须同时具备备份文件与口令。口令与备份应分离保管、双人控制。

## 日志在哪里

```bash
docker logs --tail 200 mlps-oms-app      # 容器名 = <项目名>-app，默认项目 drill
docker logs --tail 200 mlps-oms-mysql    # 容器名 = <项目名>-mysql
```

审计日志在数据库 `audit_logs` 表，采用哈希链只追加；1.2.0 起默认不自动清理，配置 `AUDIT_PRUNE_DSN` 与审批依据后才按保留期归档删除，详见 [备份与恢复](Backup-and-Restore)。
