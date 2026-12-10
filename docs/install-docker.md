# 一键安装（Docker / openEuler）

适用于全新 x86_64 Linux 服务器，从零安装可登录的等保运维管理系统（Docker + MySQL + 应用）。当前版本 **1.4.10**。

> 最终用户不需要 Go、Node.js/npm，也不需要源码。只需 Docker 环境 + 华为云 SWR（或 GHCR），或与 `install.sh` 同目录的镜像 tar。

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
| 网络 | 在线路径需可达华为云 SWR 或 GHCR；离线路径不需要外网 |

---

## 2. 在线安装（推荐）

```bash
sudo mkdir -p /opt/mlps-oms-installer
cd /opt/mlps-oms-installer
sudo curl -fsSL -o install.sh \
  https://gitee.com/habeas/mlps-oms/raw/main/deploy/install/install.sh
sudo bash install.sh --image-source swr
```

国外网络（GitHub 下载脚本 + GHCR）：

```bash
sudo curl -fsSL -o install.sh \
  https://raw.githubusercontent.com/chenjinxiang1980/mlps-oms/main/deploy/install/install.sh
sudo bash install.sh --image-source ghcr
```

说明：

- 1.4.10 镜像同时发布在华为云 SWR 与 GHCR；安装器按远端注册表 tag 自动解析最新稳定版（当前即 **1.4.10**），国内推荐 `swr`。
- `install.sh` 已内嵌基线快照，不需要再下载 baseline 相关文件。
- `--image-source` 取值：`swr`（华为云，国内推荐）、`ghcr`（GitHub）、`local`（本地 tar）。
- 安装顺序：启动 MySQL → 恢复基线快照 → 启动应用（应用入口先执行数据库迁移，再启动服务）→ 校验 `/api/health` 返回 `1.4.10`；版本不一致会中止并打印容器日志。
- `bash install.sh --help` 可查看全部参数与内嵌基线信息。

---

## 3. 离线安装（内网首选）

在可联网的机器上导出 1.4.10 镜像：

```bash
docker pull swr.cn-east-3.myhuaweicloud.com/chenjinxiang/mlps-oms:1.4.10
docker tag  swr.cn-east-3.myhuaweicloud.com/chenjinxiang/mlps-oms:1.4.10 mlps-oms:1.4.10
docker save mlps-oms:1.4.10 | gzip -1 > mlps-oms-1.4.10.tar.gz

docker pull mysql:8.0
docker save mysql:8.0 | gzip -1 > mysql-8.0.tar.gz
```

将 `install.sh`、应用镜像 tar、MySQL 镜像 tar 放入目标机同一目录，执行：

```bash
ls
# install.sh  mlps-oms-1.4.10.tar.gz  mysql-8.0.tar.gz
sudo bash install.sh --mode offline
```

- 安装器会自动发现同目录镜像 tar 并导入，默认按 **1.4.10** 安装；也可用 `--version 1.4.10` 显式指定。
- 目标机未安装 Docker 时，请先安装 Docker Engine 与 Compose v2，或使用发布方提供的离线 RPM 包。
- 内网环境不需要访问任何外部镜像仓库。

---

## 4. 安装后

- 浏览器访问 `http://<服务器IP>:8090`。
- 健康检查：

```bash
curl -fsS http://127.0.0.1:8090/api/health
# 应包含 "version":"1.4.10"
```

- 初始管理员账号：`admin`、`platformadmin`；一次性口令在安装结束时只打印一次，并写入 `/opt/mlps-oms/.env`（权限 600）。首次登录必须立即修改。
- 改密后 `.env` 中的一次性口令失效；未改密前可用 `sudo bash install.sh --show-secrets` 再次打印。

---

## 5. 已安装过：重装还是升级

安装器检测到安装目录已存在且非空时会直接停止（退出码 28），不会覆盖数据。

```bash
# A. 不保留数据：删除原目录、容器与数据卷后重装（交互输入 DELETE）
sudo bash install.sh --reinstall

# 非交互环境必须显式提供确认词
sudo bash install.sh --reinstall --confirm DELETE

# B. 保留数据：使用升级工具（自动备份 → 迁移 → 重建 app → 校验，失败回滚）
sudo bash deploy/upgrade/upgrade.sh --to 1.4.10 --dir /opt/mlps-oms
```

升级工具的获取与完整说明见[升级指南](upgrade.md)。

---

## 6. 常用参数

| 参数 | 说明 |
|---|---|
| `--mode auto\|online\|offline` | 安装来源；默认 auto（同目录有镜像 tar 时走离线） |
| `--image-source swr\|local\|ghcr` | 镜像来源；国内默认 `swr` |
| `--version <版本>` | 覆盖版本号；默认按注册表解析最新稳定 tag |
| `--install-dir <目录>` | 安装目录，默认 `/opt/mlps-oms` |
| `--port <端口>` | 应用 HTTP 端口，默认 8090 |
| `--mysql-port <端口>` | MySQL 端口，默认 3306（仅绑定 127.0.0.1） |
| `--project <名称>` | compose 项目名，默认 `drill` |
| `--tls-cert <文件> --tls-key <文件>` | 启用应用内 HTTPS |
| `--snapshot <文件>` | 覆盖内嵌基线快照 |
| `--show-secrets` | 打印尚未修改的初始口令 |
| `--reinstall --confirm DELETE` | 删除原安装与数据卷后重装 |

---

## 7. 故障处置

| 现象 | 排查方向 |
|---|---|
| 镜像拉取失败 | 确认可访问 `swr.cn-east-3.myhuaweicloud.com`；内网改用离线 tar |
| 健康检查版本不是 1.4.10 | 查看 `docker compose logs app`；确认拉取的是 `mlps-oms:1.4.10` |
| 安装目录已存在（退出码 28） | 升级用 `deploy/upgrade/upgrade.sh`；确需重装用 `--reinstall` |
| 登录失败 | 使用安装结束时打印的初始口令；确认尚未改密 |
| Docker 未安装且离线资源无 RPM | 先安装 Docker Engine + Compose v2 后重跑 |
