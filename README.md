# mlps-oms · 网络安全等级保护（等保）运维管理系统

面向医院、政府与企事业单位**内网**的网络安全等级保护（等保）运维管理平台。系统覆盖定级备案、测评整改、资产台账、漏洞管理、安全事件、网络与边界、制度整改、日常运维记录全流程，内置 JL-3 系列运维表单引擎，支持 Word/PDF 导出与印章管理；应急演练子系统作为子模块保留。

> **闭源声明**：本仓库自 2026-12-03 起闭源，不再公开任何源码、数据库迁移、Dockerfile、构建脚本与部署密钥。仓库仅维护系统说明、部署与运维文档、`deploy/` 下的一键安装与升级脚本，以及 Wiki。系统以预构建 Docker 镜像交付，源码与著作权归作者所有。

---

## 系统演示

![系统演示：定级备案、资产与漏洞、安全事件、网络与边界、应急演练在同一平台完成](docs/images/system-demo-1.3.6.png)

演示画面使用虚构数据，不含真实单位、账号或内网信息。

---

## 版本与交付

- **当前版本：1.4.5**（2026-12-06 发布）。
- 交付镜像（两个仓库内容一致）：
  - 华为云 SWR：`swr.cn-east-3.myhuaweicloud.com/chenjinxiang/mlps-oms:1.4.5`
  - GHCR：`ghcr.io/chenjinxiang1980/mlps-oms:1.4.5`
  - 日期标签 `1.4.5-20261206` 与 `1.4.5` 指向同一镜像，任选其一。
- 交付形态：预构建 Docker 镜像（Go 单体服务 + MySQL 8.0），前端静态资源由服务端直接托管。
- 使用方**不需要** Go、Node.js/npm，也**不需要**源码或构建工具链。
- 镜像 digest：`sha256:b69ef2078cf871ffa37cd4a1004a3256139f4d9895236903cf701b4ef6dc129c`；镜像 ID（config digest）：`sha256:35a35a568a39e7d48f8fa1aba152daca0cfb3eae76b53d9af5431794366b2aa9`。

### 1.4.5 主要变更

- **安全设备告警聚合**：左右分栏，左侧按告警对象 IP、右侧按告警名称聚合；矩阵支持等高滚动、明细下钻、整批转单与单条加白，新增「未处置 / 已转单 / 已加入白名单 / 已处置 / 已判误报」处置状态筛选；默认排除观察模式误报白名单，可按需勾选包含。
- **工单中心**：默认按报单时间倒序，支持按科室、处理人、报单时间范围筛选；同时间记录以工单 ID 作为稳定次序，翻页不重不漏。
- **预算明细**：新增数量字段，金额按「单价 × 数量」自动计算并保留两位小数；数量为 0 时金额按 0 计算并提示；历史明细按数量 1 回填，不改变既有非零金额与合计。
- **表单连续签署**：由硬性阻断改为合规提示（等保 2.0 职责分离提示），确认后可继续签署，步骤标记“连续签署”并留痕，导出件显式标注。
- **其他 1.4.x 能力**：安全设备观察模式告警中心与 SIP-Logger 平台告警采集（1.4.1）；JL-3-04 陪同人部门授权（1.4.1）。

升级到 1.4.5 从 1.3.6 起携带 `0254`–`0259` 共 6 条数据库迁移，均含 DDL，升级前必须备份。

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
| 网络 | 在线路径需可达华为云 SWR 或 GHCR；离线路径不需要外网 |

### 路径一：在线安装（推荐）

国内网络（Gitee 下载脚本 + 华为云 SWR）：

```bash
sudo mkdir -p /opt/mlps-oms-installer
cd /opt/mlps-oms-installer
sudo curl -fsSL -o install.sh \
  https://gitee.com/habeas/mlps-oms/raw/main/deploy/install/install.sh
sudo bash install.sh --image-source swr
```

国外网络（GitHub 下载脚本 + GHCR）：

```bash
sudo mkdir -p /opt/mlps-oms-installer
cd /opt/mlps-oms-installer
sudo curl -fsSL -o install.sh \
  https://raw.githubusercontent.com/chenjinxiang1980/mlps-oms/main/deploy/install/install.sh
sudo bash install.sh --image-source ghcr
```

- 1.4.5 镜像同时发布在华为云 SWR 与 GHCR，两个仓库内容一致；国内推荐 SWR，国外可走 GHCR。
- `install.sh` 默认版本为 **1.4.5**，也可用 `--version 1.4.5` 显式指定。
- `install.sh` 已内嵌基线快照，无需额外下载 baseline 文件；安装日志会打印目标版本与内嵌基线。
- 安装顺序为：启动 MySQL → 恢复基线快照 → 启动应用（应用入口先执行数据库迁移，再启动服务）→ 校验 `/api/health` 返回 `1.4.5`。
- 离线安装使用 `--image-source local`（等价于 `--mode offline`），详见下文。
- `bash install.sh --help` 可查看全部参数。

### 路径二：离线安装（内网首选）

在可联网的机器上导出 1.4.5 镜像，再与 `install.sh` 放入目标机同一目录：

```bash
docker pull swr.cn-east-3.myhuaweicloud.com/chenjinxiang/mlps-oms:1.4.5
docker tag  swr.cn-east-3.myhuaweicloud.com/chenjinxiang/mlps-oms:1.4.5 mlps-oms:1.4.5
docker save mlps-oms:1.4.5 | gzip -1 > mlps-oms-1.4.5.tar.gz

docker pull mysql:8.0
docker save mysql:8.0 | gzip -1 > mysql-8.0.tar.gz
```

目标机目录只需以下文件：

```text
install.sh
mlps-oms-1.4.5.tar.gz
mysql-8.0.tar.gz
```

```bash
sudo bash install.sh --mode offline
```

- 安装器自动发现同目录 `mlps-oms-*.tar.gz` 与 `mysql-8.0.tar.gz`，默认按 **1.4.5** 安装；也可用 `--version 1.4.5` 显式指定。
- 目标机未安装 Docker 时，请先安装 Docker Engine 与 Compose v2，或使用发布方提供的离线 RPM 包。
- 内网环境不需要访问任何外部镜像仓库。

### 安装后

- 浏览器访问 `http://<服务器IP>:8090`。
- 健康检查：`curl -fsS http://127.0.0.1:8090/api/health`，应返回 `"version":"1.4.5"`。
- 初始管理员账号与一次性口令由安装器生成，安装结束时**只打印一次**，并写入安装目录下的 `.env`（权限 600）。首次登录必须立即修改口令。
- 重装与升级：安装目录已存在时安装器会拒绝覆盖；升级请使用 `deploy/upgrade/upgrade.sh`，详见[升级指南](docs/upgrade.md)。

---

## 升级与回滚

升级到 1.4.5：

```bash
# 查看当前版本
sudo bash deploy/upgrade/upgrade.sh --status --dir /opt/mlps-oms

# 预演，不做任何变更
sudo bash deploy/upgrade/upgrade.sh --to 1.4.5 --dry-run --dir /opt/mlps-oms

# 正式升级：自动备份 → 数据库迁移 → 切换镜像 → 重建应用 → 健康检查；失败自动回滚
sudo bash deploy/upgrade/upgrade.sh --to 1.4.5 --dir /opt/mlps-oms
```

- 升级顺序与安装一致：**先迁移、再启动**。工具先校验版本链与目标镜像，再对整库做加密备份并做恢复演练，然后用目标镜像内置迁移器执行数据库升级，迁移成功后切换镜像并重建容器，最后校验健康检查。
- 升级前自动生成整库加密备份并做恢复演练，备份保存在 `<部署目录>/backups/upgrade-<from>-to-1.4.5-<时间戳>/`，包含 `db.sql.gz`、`compose.bak` 与 `SHA256SUMS`。
- 运行状态与日志分别写入 `<部署目录>/.upgrade-runs/` 与 `<部署目录>/logs/`。
- 迁移、镜像切换或健康检查失败时，工具自动回滚到升级前镜像并整库恢复；自动回滚失败时，日志会打印手工恢复步骤（备份目录、`compose.bak`、整库恢复与旧版启动命令）。
- 升级后校验：`/api/health` 返回 `1.4.5`，容器全部 healthy，登录与关键台账正常。
- 完整的升级矩阵、离线升级与人工回滚步骤见[升级指南](docs/upgrade.md)。

> 1.4.5 从 1.3.6 升级携带 6 条数据库迁移（含 DDL，**不可**只回滚镜像），回滚必须使用升级前整库备份。

---

## 镜像获取

| 仓库 | 镜像地址 |
|---|---|
| 华为云 SWR（国内推荐） | `swr.cn-east-3.myhuaweicloud.com/chenjinxiang/mlps-oms:1.4.5` |
| GitHub GHCR | `ghcr.io/chenjinxiang1980/mlps-oms:1.4.5` |

- 日期标签：`.../mlps-oms:1.4.5-20261206`，与 `1.4.5` 为同一镜像，便于按发布日归档。
- 两处 manifest digest 均为 `sha256:b69ef2078cf871ffa37cd4a1004a3256139f4d9895236903cf701b4ef6dc129c`，拉取后的镜像 ID 与生产一致（`sha256:35a35a56...`）。
- 镜像本身不含任何凭据，数据库口令、JWT/SESSION 密钥、备份口令均由安装器随机生成。
- 离线场景可 `docker save` 导出为 tar，在目标机 `docker load` 或交给安装器自动导入。
- 具体说明见[镜像说明](docs/docker-image.md)。

---

## 仓库内容

本仓库仅维护以下内容，不包含源码、Dockerfile、构建脚本或数据库迁移文件：

```text
README.md
LICENSE
docs/                      # 安装、升级、运维、镜像说明
deploy/install/            # 一键安装脚本
deploy/upgrade/            # 升级工具与版本清单
deploy/linux/              # nginx / Caddy 反向代理样例
wiki/                      # Wiki 源文件（同步到 GitHub / Gitee Wiki）
```

---

## 文档

- [一键安装（Docker / openEuler）](docs/install-docker.md)
- [运维手册（TLS、备份恢复、日常检查）](docs/operations.md)
- [升级指南（含回滚）](docs/upgrade.md)
- [镜像说明](docs/docker-image.md)
- 更多安装、升级、配置与常见问题见 Gitee Wiki：<https://gitee.com/habeas/mlps-oms/wiki>

---

## 许可证与使用范围

- 本仓库公开的**文档与部署脚本**采用 MIT 许可证，详见 [LICENSE](LICENSE)。
- **系统源码不再公开**，不随本仓库分发；源码著作权归作者所有。
- 未经授权，不得对系统进行反向工程、二次分发或用于未授权的商业用途。
