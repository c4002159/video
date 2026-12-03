# 后端 Agent 计划

只在 `../video-wt-backend` 工作，分支是 `feat/backend-workbench`。

## 允许修改

- `src/`
- `.gitignore`

不改 `frontend/`，不在 `main` 上写业务代码。

## 合并前本地门禁

在该 worktree 中依次执行：

```bash
mvn test
mvn package -DskipTests
```

两项都通过后，再向 `main` 提 PR。PR 必须等 GitHub Actions CI 全绿才能合并。

## 合并位置

`feat/backend-workbench` 先于前端分支合并。合并后前端再 rebase 到 `origin/main`。
