# 广告视频工作台改造：主控计划

基线是上游 `aiden-liu413/ad-video-gen-java` 的提交 `6a7ec59`（`fix(agent): 解析分镜脚本时长`）。`origin` 指向 `https://github.com/c4002159/video`，`upstream` 保留 `https://github.com/aiden-liu413/ad-video-gen-java`。

`main` 只接收计划、CI 和已经通过门禁的合并。业务代码不直接写在 `main` 上。

## 工作树

| 角色 | 路径 | 分支 | 允许修改 |
| --- | --- | --- | --- |
| 后端 | `../video-wt-backend` | `feat/backend-workbench` | `src/`、`.gitignore` |
| 前端 | `../video-wt-frontend` | `feat/frontend-workbench` | `frontend/` |

两个 Agent 各自只在自己的 worktree 里工作。

## 合并顺序

1. 后端先在本地通过 `mvn test` 和 `mvn package -DskipTests`，再提 PR 到 `main`。GitHub Actions 全绿后，合并 `feat/backend-workbench`。
2. 前端 worktree 执行 `git rebase origin/main`，做联调自测。本地通过 `npm ci` 和 `npm run build` 后，再提 PR 到 `main`。
3. CI 全绿后，合并 `feat/frontend-workbench`。

## CI

指向 `main` 的 PR 由 `.github/workflows/ci.yml` 检查：

- 后端：安装 ffmpeg 后执行 `mvn -B test`。Java 版本与仓库 `.java-version` 和 `pom.xml` 一致，当前为 17。
- 前端：在 `frontend/` 执行 `npm ci` 和 `npm run build`。
