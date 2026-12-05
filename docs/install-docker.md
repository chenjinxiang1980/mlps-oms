# 一键安装（Docker / openEuler）

适用于全新 x86_64 Linux 服务器，从零安装可登录的等保运维管理系统（Docker + MySQL + 应用）。

> 最终用户不需要 Go、Node.js/npm，也不需要源码。只需 Docker 环境 + 在线镜像源，或与 `install.sh` 同目录的镜像 tar。

---

## 1. 前置条件

| 项 | 要求 |
|---|---|
| 系统 | x86_64 Linux；优先 openEuler 24.03 LTS-SP1（实机验证）；统信 UOS Server 20 兼容可选 |
| 权限 | root（`sudo`） |
| 内存 | ≥ 2 GB |
| 磁盘 | 安装目录所在分区 ≥ 3 GB 可用（建议 ≥ 5 GB）；离线场景另需两个镜像 tar（约 450 MB） |
| 端口 | 8090（应用）；514/udp（如启用 Syslog 接收）；3306 仅绑定 127.0.0.1；启用 TLS 时 8443 |
| 目录 | 默认 `/opt/mlps-oms`；自定义 `--install-dir` 时父目录必须已存在 |
| 容器 | Docker Engine 20.10+ 与 Compose v2；未安装时在线路径会尝试自动补齐 |
| 网络 | 在线路径需可达 GHCR 或华为云 SWR；离线路径不需要外网 |

---

## 2. 在线安装（推荐）

```bash
sudo mkdir -p /opt/mlps-oms-installer
cd /opt/mlps-oms-installer
sudo curl -fsSL -o install.sh \
  https://gitee.com/habeas/mlps-oms/raw/main/deploy/install/install.sh
sudo bash install.sh --image-source swr
```

国外网络可将下载地址替换为 GitHub raw，并使用 `--image-source ghcr`：

```bash
sudo curl -fsSL -o install.sh \
  https://raw.githubusercontent.com/chenjinxiang1980/mlps-oms/main/deploy/install/install.sh
sudo bash install.sh --image-source ghcr
```

说明：

- `install.sh` 已内嵌基线快照，不需要再下载 baseline 相关文件。
- `--image-source` 取值：`swr`（华为云，国内推荐）、`ghcr`（GitHub）、`local`（本地 tar）；不指定时自动探测。
- `bash install.sh --help` 可查看全部参数与内嵌基线信息。

---

## 3. 离线安装（内网首选）

在可联网的机器上导出镜像：

```bash
docker pull swr.cn-east-3.myhuaweicloud.com/chenjinxiang/mlps-oms:<版本>
docker tag  swr.cn-east-3.myhuaweicloud.com/chenjinxiang/mlps-oms:<版本> mlps-oms:<版本>
docker save mlps-oms:<版本> | gzip -1 > mlps-oms-<版本>.tar.gz

docker pull mysql:8.0
docker save mysql:8.0 | gzip -1 > mysql-8.0.tar.gz
```

将 `install.sh`、应用镜像 tar、MySQL 镜像 tar 放入目标机同一目录，执行：

```bash
ls
# install.sh  mlps-oms-<版本>.tar.gz  mysql-8.0.tar.gz
sudo bash install.sh --mode offline
```

- 安装器会自动发现同目录镜像 tar 并导入；也可用 `--image-tar`、`--mysql-tar` 显式指定。
- 目标机未安装 Docker 时，请先安装 Docker Engine 与 Compose v2，或使用发布方提供的离线 RPM 包。
- 内网环境不需要访问任何外部镜像仓库。

---

## 4. 安装后

- 浏览器访问 `http://<服务器IP>:8090`。
- 健康检查：

```bash
curl -fsS http://127.0.0.1:8090/api/health
```

- 初始管理员账号与一次性口令由安装器生成，安装结束时**只打印一次**，同时写入安装目录下的 `.env`（权限 600）。
- **首次登录必须立即修改口令**；改密后 `.env` 中的一次性口令失效。
- 默认 compose 项目为 `drill`；多实例安装时用 `--project` 区分项目名。

---

## 5. TLS（对外访问必须）

面向非本机访问时必须启用 HTTPS，二选一：

1. **应用内 HTTPS**：安装时指定 `--tls-cert` 与 `--tls-key`，或设置 `TLS_ENABLED=true` 等变量。
2. **反向代理卸载**：应用保持明文 8090，仅监听本机，由 Nginx/Caddy 终止 TLS。

反向代理样例：

- Nginx：[deploy/linux/nginx-mlps-oms.conf](../deploy/linux/nginx-mlps-oms.conf)
- Caddy：[deploy/linux/Caddyfile.example](../deploy/linux/Caddyfile.example)

无论哪种方式，都应将实际代理来源网段写入 `TRUSTED_PROXIES`，否则审计日志记录的是代理地址而非真实客户端地址。

---

## 6. 重装与升级

安装目录已存在且非空时，安装器会直接停止，不会覆盖数据。

- **不保留数据重装**（不可逆）：

```bash
sudo bash install.sh --reinstall
# 非交互环境：sudo bash install.sh --reinstall --confirm DELETE
```

- **保留数据升级**：使用升级工具，详见[升级指南](upgrade.md)。

```bash
sudo bash deploy/upgrade/upgrade.sh --to <目标版本> --dir /opt/mlps-oms
```

---

## 7. Syslog 接收（可选）

如接入安全设备 Syslog：

- 安装器会在 `.env` 写入 `SIP_SYSLOG_ENABLED`、`SIP_SYSLOG_PORT`、`SIP_SYSLOG_BIND` 等默认值，页面配置优先。
- 在防火墙放行对应 UDP/TCP 端口，仅允许安全设备来源访问。
- 在“系统设置 → 安全设备接入”中填写监听地址、端口与允许来源后启用。

---

## 8. 常见问题

| 现象 | 排查 |
|---|---|
| 8090 被占用 | `ss -lntp | grep 8090`，更换 `--port` 或释放端口 |
| 镜像拉取失败 | 检查到 SWR/GHCR 的网络；内网改用离线 tar |
| 容器未 healthy | `docker compose -f <安装目录>/docker-compose.yml ps`，查看 mysql/app 日志 |
| 健康检查失败 | `curl -v http://127.0.0.1:8090/api/health`，确认 MySQL 已就绪 |
| 忘记初始口令 | 未改密前可用 `sudo bash install.sh --show-secrets`；已改密需走找回流程 |
| 安装目录已存在 | 安装器不会覆盖；升级用 `deploy/upgrade/upgrade.sh`，重装用 `--reinstall` |
| 上传失败 | 检查磁盘空间与 `UPLOAD_MAX_MB`，反向代理同步调整 `client_max_body_size` |

更多问题见 [运维手册](operations.md) 与 Gitee Wiki：<https://gitee.com/habeas/mlps-oms/wiki>
