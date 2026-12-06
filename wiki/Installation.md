# 安装

**最终用户不需要 Go、Node.js/npm，也不需要源码。** 只需要一台 x86_64 Linux（优先 openEuler 24.03 LTS-SP1）和 Docker 环境：

- **在线**：只下载一个 `install.sh`（基线快照已内嵌），镜像从华为云 SWR 或 GHCR 拉取；
- **离线**：把 `install.sh` 与两个镜像 tar 放同一目录，一条命令安装，目标机无需外网。

当前安装版本：**1.4.5**。

## 前置条件

| 项 | 要求 |
|---|---|
| 操作系统 | x86_64 Linux；**优先 openEuler 24.03 LTS-SP1**（实机验证），**统信 UOS Server 20** 兼容可选 |
| 权限 | root（`sudo`） |
| 容器 | Docker Engine 20.10+ 与 Compose v2（`docker compose`）；未安装时在线路径会尝试自动补齐 |
| 内存 | ≥ 2 GB |
| 磁盘 | 安装目录所在分区 ≥ 3GB 可用（建议 ≥ 5GB）；离线场景另需两个镜像 tar（约 450 MB） |
| 端口 | 8090（应用）空闲；3306 仅绑定 127.0.0.1；启用应用内 TLS 时 8443；可选 514/udp |
| 目录 | 默认 `/opt/mlps-oms`；自定义 `--install-dir` 时**父目录必须已存在** |
| 网络 | 在线路径需可达华为云 SWR 或 GHCR；离线路径不需要外网 |

## 路径一：在线安装（只下一个文件，推荐）

国内（Gitee）：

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

- 基线快照已内嵌在 `install.sh` 里，**不需要再下载 baseline 相关文件**；`bash install.sh --help` 末尾会打印内嵌基线与目标版本。
- 1.4.5 镜像同时发布在华为云 SWR 与 GHCR，内容一致；国内推荐 `--image-source swr`，国外可用 `--image-source ghcr`。
- 安装器会依次完成：前置检查 → 检查/安装 Docker 与 Compose → 拉取 1.4.5 镜像 → 生成随机强口令 `.env`（权限 600）→ 启动 MySQL → 恢复内嵌基线快照 → 启动应用（应用入口先执行数据库迁移，再启动服务）→ 校验 `/api/health` 版本为 `1.4.5` → 打印访问地址与一次性初始口令。

## 路径二：离线安装（install.sh 与镜像 tar 同目录，内网首选）

目标机目录里只放三个文件：

```text
install.sh
mlps-oms-1.4.5.tar.gz
mysql-8.0.tar.gz
```

然后执行：

```bash
sudo bash install.sh --mode offline
```

镜像 tar 在能联网的机器上导出：

```bash
docker pull swr.cn-east-3.myhuaweicloud.com/chenjinxiang/mlps-oms:1.4.5
docker tag  swr.cn-east-3.myhuaweicloud.com/chenjinxiang/mlps-oms:1.4.5 mlps-oms:1.4.5
docker save mlps-oms:1.4.5 | gzip -1 > mlps-oms-1.4.5.tar.gz
docker pull mysql:8.0
docker save mysql:8.0 | gzip -1 > mysql-8.0.tar.gz
```

目标机不需要外网，也不需要仓库源码；安装器自动发现同目录 tar 并导入，默认版本为 **1.4.5**（可用 `--version 1.4.5` 显式指定）。目标机未装 Docker 时需先安装引擎与 Compose v2，或使用发布方提供的离线 RPM 包。

## 安装后：访问与初始口令

- 浏览器访问 `http://<服务器IP>:8090`（登录页是 `/`）。
- 健康检查：`curl -fsS http://127.0.0.1:8090/api/health`，应返回 `"version":"1.4.5"`。
- 初始账号：`admin`、`platformadmin`；口令在安装结束时**只打印一次**，同时写入 `/opt/mlps-oms/.env`（权限 600）。
- **首次登录必须立即修改初始口令**；改密后 `.env` 中的一次性口令失效。未改密前可用 `sudo bash install.sh --show-secrets` 再次打印。

## 镜像源选择

| 参数 | 说明 |
|---|---|
| `--image-source swr` | 默认。`swr.cn-east-3.myhuaweicloud.com/chenjinxiang/mlps-oms:<版本>` |
| `--image-source local` | 使用本地镜像 tar（等价 `--mode offline`），不访问镜像仓库 |
| `--image-source ghcr` | `ghcr.io/chenjinxiang1980/mlps-oms:<版本>`；1.4.5 已发布，内容与 SWR 一致 |

1.4.5 默认版本由脚本内置，离线安装也可用 `--version 1.4.5` 覆盖。

## 容器名与多实例

容器名跟随 compose 项目名（`--project`）：

| `--project` | 容器名 |
|---|---|
| `drill`（默认） | `mlps-oms-mysql` / `mlps-oms-app` |
| 任意其它名称（如 `drilltest`） | `<项目名>-mysql` / `<项目名>-app` |

同一台机器上跑第二套时，必须同时更换安装目录、项目名与端口，两套互不影响：

```bash
sudo bash install.sh \
  --install-dir /home/test/mlps-oms --project drilltest \
  --port 18090 --mysql-port 13306
```

`docker logs`、`docker exec` 等命令里的容器名请按上表替换。

## 已安装过：重装还是升级

检测到安装目录已存在且非空时，安装器直接停止（退出码 28），不会覆盖数据：

```bash
# A. 不保留数据：删除原目录、容器与数据卷后重装（交互输入 DELETE 确认）
sudo bash install.sh --reinstall

# 非交互环境必须显式提供确认词
sudo bash install.sh --reinstall --confirm DELETE

# B. 保留数据：用升级工具（备份 → 迁移 → 重建 app → 校验，失败回滚）
sudo bash deploy/upgrade/upgrade.sh --to 1.4.5 --dir /opt/mlps-oms
```

升级工具不在 `install.sh` 内，从 Gitee 取该目录（8 个文件）：

```bash
sudo mkdir -p /opt/mlps-oms-upgrade/lib && cd /opt/mlps-oms-upgrade
for f in upgrade.sh manifest.json lib/00-common.sh lib/10-manifest.sh \
         lib/20-backup.sh lib/30-migrate.sh lib/40-compose.sh lib/50-rollback.sh; do
  sudo curl -fsSL -o "$f" "https://gitee.com/habeas/mlps-oms/raw/main/deploy/upgrade/$f"
done
sudo bash upgrade.sh --to 1.4.5 --dir /opt/mlps-oms
```

## 安装后检查

```bash
docker compose -f /opt/mlps-oms/docker-compose.yml ps
curl -fsS http://127.0.0.1:8090/api/health
```

容器均为 `healthy`、健康检查返回 `"version":"1.4.5"` 后，浏览器访问 `http://<服务器IP>:8090`。

## 进一步阅读

- [升级](Upgrade)
- [回滚](Rollback)
- [配置项](Configuration)
- [常见问题](FAQ)
- 仓库文档：[一键安装](https://gitee.com/habeas/mlps-oms/blob/main/docs/install-docker.md)、[运维手册](https://gitee.com/habeas/mlps-oms/blob/main/docs/operations.md)、[镜像说明](https://gitee.com/habeas/mlps-oms/blob/main/docs/docker-image.md)
