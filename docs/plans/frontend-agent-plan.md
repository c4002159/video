# 前端 Agent 计划

只在 `../video-wt-frontend` 工作，分支是 `feat/frontend-workbench`。

## 允许修改

- `frontend/`

不改 `src/`，不在 `main` 上写业务代码。

## 等待后端先合并

`feat/backend-workbench` 合并进 `main` 之后，在本 worktree 执行：

```bash
git rebase origin/main
```

然后做联调自测。

## 合并前本地门禁

在 `frontend/` 中依次执行：

```bash
npm ci
npm run build
```

两项都通过后，再向 `main` 提 PR。PR 必须等 GitHub Actions CI 全绿才能合并。
