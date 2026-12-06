# 镜像说明

系统以预构建 Docker 镜像交付，镜像内已包含应用二进制、前端静态资源、迁移器与初始化程序，使用方无需源码或构建工具链。当前版本 **1.4.5**。

---

## 1. 镜像地址

| 用途 | 地址 |
|---|---|
| 华为云 SWR（国内推荐） | `swr.cn-east-3.myhuaweicloud.com/chenjinxiang/mlps-oms:1.4.5` |
| GHCR | `ghcr.io/chenjinxiang1980/mlps-oms:1.4.5` |
| 日期标签（两仓库同名） | `1.4.5-20261206` |
| MySQL | `mysql:8.0` |

- `1.4.5` 与 `1.4.5-20261206` 指向同一镜像，两处 registry 的 manifest digest 均为 `sha256:b69ef2078cf871ffa37cd4a1004a3256139f4d9895236903cf701b4ef6dc129c`。
- 镜像 ID（config digest）为 `sha256:35a35a568a39e7d48f8fa1aba152daca0cfb3eae76b53d9af5431794366b2aa9`，与生产运行镜像一致。
- 镜像为 x86_64（linux/amd64）构建，适用于 openEuler、统信 UOS Server 等 x86_64 发行版。
- 旧版本 `1.0.0` / `1.0.1` / `1.1` / `1.2.0` / `1.3.6` 仍在 SWR 保留；1.4.5 同时发布到 SWR 与 GHCR，内容一致。

---

## 2. 镜像内容

- Go 单体应用服务（静态编译，无外部运行时依赖）；
- 前端静态资源（由应用服务直接托管）；
- 数据库迁移器与初始化程序（容器启动时按需执行）；
- 入口脚本（等待数据库就绪、执行迁移、启动服务）。

镜像**不包含**任何凭据、证书或单位私有配置；这些内容全部由使用方在部署时提供。

---

## 3. 获取与分发

### 3.1 在线拉取

```bash
docker pull swr.cn-east-3.myhuaweicloud.com/chenjinxiang/mlps-oms:1.4.5
# 或 GHCR
docker pull ghcr.io/chenjinxiang1980/mlps-oms:1.4.5
```

### 3.2 离线导出与导入

在有网络的机器上：

```bash
docker pull swr.cn-east-3.myhuaweicloud.com/chenjinxiang/mlps-oms:1.4.5
docker tag  swr.cn-east-3.myhuaweicloud.com/chenjinxiang/mlps-oms:1.4.5 mlps-oms:1.4.5
docker save mlps-oms:1.4.5 | gzip -1 > mlps-oms-1.4.5.tar.gz

docker pull mysql:8.0
docker save mysql:8.0 | gzip -1 > mysql-8.0.tar.gz
```

在目标机：

```bash
gunzip -c mlps-oms-1.4.5.tar.gz | docker load
gunzip -c mysql-8.0.tar.gz | docker load
```

推荐直接使用[一键安装](install-docker.md)的离线模式，安装器会自动发现并导入同目录的镜像 tar。

---

## 4. 运行要求

| 项 | 要求 |
|---|---|
| 架构 | x86_64 |
| Docker | Engine 20.10+，Compose v2 |
| 内存 | ≥ 2 GB |
| 磁盘 | 安装目录 ≥ 3 GB 可用（建议 ≥ 5 GB） |
| 端口 | 8090；3306 仅本机；TLS 时 8443；可选 514/udp |
| 数据库 | MySQL 8.0（由安装器一并部署） |

运行所需环境变量（数据库账号、JWT/SESSION 密钥、备份口令、恢复口令等）由安装器随机生成并写入 `.env`，请勿使用弱口令或默认值。

---

## 5. 版本校验

```bash
docker image inspect swr.cn-east-3.myhuaweicloud.com/chenjinxiang/mlps-oms:1.4.5 \
  --format '{{index .RepoDigests 0}}'
curl -fsS http://127.0.0.1:8090/api/health
```

- 镜像 digest 应为 `sha256:b69ef2078cf871ffa37cd4a1004a3256139f4d9895236903cf701b4ef6dc129c`。
- 健康检查应返回 `"version":"1.4.5"`；不一致时不要继续升级或交付。

---

## 6. 安全说明

- 镜像不预置任何账号口令；首次安装由安装器生成一次性初始口令。
- 生产环境必须启用 HTTPS。
- 不要把 `.env`、证书私钥、备份口令提交到仓库或随镜像分发。
- 建议为镜像仓库访问使用只读凭据，并定期轮换。
- 升级前先备份，升级后做健康检查。

---

## 7. 常见问题

| 问题 | 处理 |
|---|---|
| 拉取镜像失败 | 确认可访问 `swr.cn-east-3.myhuaweicloud.com`，或使用离线 tar |
| `docker load` 报格式错误 | 确认文件为 `docker save` 产物且完整（校验 SHA256） |
| 启动后立即退出 | 检查 `.env` 必填项、证书路径与数据库连通性 |
| 版本不一致 | 确认 compose 中的镜像 tag 为 `1.4.5`，并检查 `/api/health` |

安装步骤见[一键安装](install-docker.md)，日常维护见[运维手册](operations.md)。
