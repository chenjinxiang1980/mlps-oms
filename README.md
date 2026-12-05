# mlps-oms · 网络安全等级保护（等保）运维管理系统

面向医院、政府与企事业单位**内网**的网络安全等级保护（等保）运维管理平台。系统覆盖定级备案、测评整改、资产台账、漏洞管理、安全事件、网络与边界、制度整改、日常运维记录全流程，内置 JL-3 系列运维表单引擎，支持 Word/PDF 导出与印章管理；应急演练子系统作为子模块保留。

> **闭源声明**：自 2026-12-03 起，本仓库不再公开任何源码、数据库迁移、构建脚本与部署密钥。仓库仅保留系统说明、部署与运维文档、一键安装脚本及镜像说明。系统以预构建 Docker 镜像交付，源码与著作权归作者所有。

---

## 版本与交付

- **计划发布版本：1.3.0**（预构建镜像发布后即可安装）。
- 交付形态：预构建 Docker 镜像（Go 单体服务 + MySQL 8.0），前端静态资源由服务端直接托管。
- 使用方**不需要** Go、Node.js/npm，也**不需要**源码或构建工具链。
- 镜像标签与可用性以本仓库 Release 页面及镜像仓库公布的信息为准。

---

## 部署方式

### 前置条件

| 项 | 要求 |
|---|---|
| 系统 | x86_64 Linux；优先 openEuler 24.03 LTS-SP1（实机验证），统信 UOS Server 20 兼容可选 |
| 权限 | root（`sudo`） |
| 容器 | Docker Engine 20.10+ 与 Compose v2（`docker compose`）；未安装时在线路径会尝试自动安装 |
| 内存 | ≥ 2 GB |
| 磁盘 | 安装目录所在分区 ≥ 3 GB 可用（建议 ≥ 5 GB）；离线场景另需两个镜像 tar（约 450 MB） |
| 端口 | 8090（应用）空闲；514/udp（如启用 Syslog 接收）；3306 仅绑定 127.0.0.1；启用 TLS 时 8443 |
| 目录 | 默认安装到 `/opt/mlps-oms`；自定义 `--install-dir` 时父目录必须已存在 |
| 网络 | 在线路径需可达 GHCR 或华为云 SWR；离线路径不需要外网 |

### 路径一：在线安装（推荐）

国内网络（Gitee）：

```bash
sudo mkdir -p /opt/mlps-oms-installer
cd /opt/mlps-oms-installer
sudo curl -fsSL -o install.sh \
  https://gitee.com/habeas/mlps-oms/raw/main/deploy/install/install.sh
sudo bash install.sh --image-source swr
```

国外网络（GitHub）：

```bash
sudo mkdir -p /opt/mlps-oms-installer
cd /opt/mlps-oms-installer
sudo curl -fsSL -o install.sh \
  https://raw.githubusercontent.com/chenjinxiang1980/mlps-oms/main/deploy/install/install.sh
sudo bash install.sh --image-source ghcr
```

- `install.sh` 已内嵌基线快照，无需额外下载 baseline 文件。
- 镜像源三选一：`swr`（华为云，国内推荐）、`ghcr`（GitHub）、`local`（本地 tar）。不指定时自动探测，非交互环境优先 SWR。
- `bash install.sh --help` 可查看全部参数。

### 路径二：离线安装（内网首选）

在可联网的机器上导出镜像，再与 `install.sh` 放入目标机同一目录：

```bash
docker pull swr.cn-east-3.myhuaweicloud.com/chenjinxiang/mlps-oms:<版本>
docker tag  swr.cn-east-3.myhuaweicloud.com/chenjinxiang/mlps-oms:<版本> mlps-oms:<版本>
docker save mlps-oms:<版本> | gzip -1 > mlps-oms-<版本>.tar.gz

docker pull mysql:8.0
docker save mysql:8.0 | gzip -1 > mysql-8.0.tar.gz
```

目标机目录只需以下文件：

```text
install.sh
mlps-oms-<版本>.tar.gz
mysql-8.0.tar.gz
```

```bash
sudo bash install.sh --mode offline
```

目标机未安装 Docker 时，请先安装 Docker Engine 与 Compose v2，或使用发布方提供的离线 RPM 包。

### 安装后

- 浏览器访问 `http://<服务器IP>:8090`。
- 健康检查：`curl -fsS http://127.0.0.1:8090/api/health`。
- 初始管理员账号与一次性口令由安装器生成，安装结束时**只打印一次**，并写入安装目录下的 `.env`（权限 600）。首次登录必须立即修改口令。
- 重装与升级：安装目录已存在时安装器会拒绝覆盖；升级请使用 `deploy/upgrade/upgrade.sh`，详见[升级指南](docs/upgrade.md)。

---

## 镜像获取

| 仓库 | 镜像地址 |
|---|---|
| GitHub Container Registry | `ghcr.io/chenjinxiang1980/mlps-oms:<版本>` |
| 华为云 SWR | `swr.cn-east-3.myhuaweicloud.com/chenjinxiang/mlps-oms:<版本>` |

- 镜像本身不含任何凭据，数据库口令、JWT/SESSION 密钥、备份口令均由安装器随机生成。
- 离线场景可 `docker save` 导出为 tar，在目标机 `docker load` 或交给安装器自动导入。
- 具体说明见[镜像说明](docs/docker-image.md)。

---

## 文档

- [一键安装（Docker / openEuler）](docs/install-docker.md)
- [运维手册（TLS、备份恢复、日常检查）](docs/operations.md)
- [升级指南](docs/upgrade.md)
- [镜像说明](docs/docker-image.md)
- 更多安装、升级、配置与常见问题见 Gitee Wiki：<https://gitee.com/habeas/mlps-oms/wiki>

---

## 许可证与使用范围

- 本仓库公开的**文档与部署脚本**采用 MIT 许可证，详见 [LICENSE](LICENSE)。
- **系统源码不再公开**，不随本仓库分发；源码著作权归作者所有。
- 未经授权，不得对系统进行反向工程、二次分发或用于未授权的商业用途。
