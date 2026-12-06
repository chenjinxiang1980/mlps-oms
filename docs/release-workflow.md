# 发布约定：源码线与文档发布线分离

本仓库同时维护两条互不交叉的线：

| 线 | 分支 | 位置 | 内容 |
|---|---|---|---|
| 源码线 | `main` | 仅保留在本地 | 源码、数据库迁移、构建脚本、Dockerfile、测试与内部开发文档 |
| 文档发布线 | `docs-publish` | 推送到 GitHub/Gitee 的 `main` | 仅 README、Wiki、`deploy/` 与面向使用方的部署运维文档 |

`docs-publish` 基于远端 `origin/main`（`2693a23`）建立，其内容以 `main` 分支名发布到 GitHub 与 Gitee；远端不再接收源码。

## 防误推保护

本地已配置：

```bash
git config push.default nothing
git config remote.origin.push refs/heads/docs-publish:refs/heads/main
git config remote.gitee.push  refs/heads/docs-publish:refs/heads/main
```

- `remote.origin.push` / `remote.gitee.push` 固定把本地 `docs-publish` 推到远端 `main`。因此即使当前位于 `main` 分支，执行 `git push` 也只会推送文档发布线。
- `push.default=nothing` 保证在没有显式 refspec 时不按当前分支推送。
- 不要用 `git push origin main`、`git push --all`、`git push --mirror`、`git push --tags` 等命令绕过上述保护。

## 发布文档流程

1. 在 `main`（源码线）完成文档修改并提交，记下提交号 `<docs-commit>`。
2. 切到发布线并同步远端：
   ```bash
   git switch docs-publish
   git fetch origin
   git rebase origin/main
   ```
3. 从源码线挑选文档提交：
   ```bash
   git cherry-pick <docs-commit>
   ```
   也可按文件取用：`git checkout main -- README.md wiki deploy`。
4. 检查差异，确认不含源码、迁移、Dockerfile、构建脚本或内部资料：
   ```bash
   git diff origin/main
   ```
5. 预演后发布：
   ```bash
   git push --dry-run
   git push
   ```
6. 回到源码线：`git switch main`。
7. 镜像发布不经过上述分支：构建完成后照常推送 GHCR 与华为 SWR。

## 可公开的内容

- `README.md`
- `wiki/`
- `deploy/`
- `docs/` 中面向使用方的部署、安装与运维文档（如 `docker-image.md`、`install-docker.md`、`operations.md`、`upgrade.md`）

## 不要发布

- 源码、数据库迁移、`Dockerfile`、构建脚本
- 内部评审、审计、整改计划、测试记录等开发过程文档
- 任何密钥、证书、内网地址与真实数据
