# 前端 Agent 计划

## 工作区

- **路径**：`G:/工作材料/11.23-11.30/video-wt-frontend`（或 `../video-wt-frontend`）
- **分支**：`feat/frontend-workbench`
- **远程**：`origin` → `c4002159/video`

确认：

```bash
git status -sb
git branch --show-current   # 应为 feat/frontend-workbench
```

## 允许与禁止

### 允许修改（默认）

| 范围 | 说明 |
| --- | --- |
| `frontend/**` | 含 `src/main.tsx`、`styles.css`、`vite.config.ts`、`package.json` / lock（仅前端依赖时） |

业务与样式集中在 `main.tsx` + `styles.css`；非必要不引入新 UI 库或大规模拆文件（见 `AGENTS.md`）。

### 禁止

- 任何 `src/**`（含后端测试与配置）
- 在 `main` 上直接提交业务
- 提交 `frontend/dist/`、`node_modules/` 等

### 需主控协调

根目录 `pom.xml`（前端打包进 Spring Boot）、`.github/**`、全仓 `README`/`AGENTS.md`。Vite 代理目标默认 `http://localhost:8080`，一般只改 `frontend/vite.config.ts` 即可。

## 必读上下文

`AGENTS.md` 前端相关要点：

- API 基址：`VITE_API_BASE`；开发态默认请求 `http://127.0.0.1:8080`
- Stepper 阶段合并规则（图片/视频评估、RUNNING 遮罩仅当前阶段）
- 分镜 / 选片按 `shotId` 自然序兜底
- 重燃抽屉：只编辑参数，不展示历史候选素材
- 审核页：左侧分镜导航固定，右侧滚动；保持现有青蓝紧凑风格

## 依赖后端合并

**默认假定**：联调与最终 PR 基于已包含后端改动的 `origin/main`。

在后端 PR 合并后执行：

```bash
git fetch origin
git rebase origin/main
```

若 rebase 冲突且落在 `frontend/` 外，**停止**并联系主控；不要为解决冲突去改 `src/`。

后端未合并前可本地开发，但：

- 接口字段以 **当前 `main` 上后端** 为准；兼容即将合并的后端时，在 PR 中写「依赖 #PR号 / 待后端合并后 rebase」
- **禁止** 在提 PR 时仍基于不含后端改动的旧 `main`

## 本地开发与联调

```bash
cd frontend
npm ci
npm run dev
```

访问 `http://localhost:8002`。另开终端在 **后端 worktree 根** 运行 `mvn spring-boot:run`（8080）。

生产态预览（可选）：

```bash
npm run build
npm run preview
```

## 合并前本地门禁（必做）

```bash
cd frontend
git diff --check   # 若在仓库根有未提交前端改动，先在根目录执行
npm ci
npm run build
```

`npm run build` = `tsc && vite build`，与 CI 一致。  
纯布局改动无前端单测时，PR 说明中写明「仅布局/CSS，已 `npm run build`」（见 `AGENTS.md`）。

## 推送与 PR

```bash
git fetch origin
git push -u origin feat/frontend-workbench
```

- 目标分支：`main`
- 标题示例：`fix(frontend): 视频审核分镜导航固定布局`
- 合并顺序：**后端已合入 `main` 且本分支已 rebase 并联调通过后** 再提 PR
- 合并条件：本地 `npm run build` 通过 + CI 全绿

PR 附 **UI 截图**（创建 / 分镜 / 选片 / 合成等受影响阶段）。

## 与后端的接口对齐

Rebase 后检查 `main.tsx` 中：

- 请求路径与后端 Controller 一致
- 任务状态与 Stepper 映射未漏新状态
- 错误提示与 8080 不可达场景仍合理

后端 PR 的「API 变更」小节是前端修改依据。

## 常见失误

| 问题 | 处理 |
| --- | --- |
| 未 rebase 导致 CI 通过但联调失败 | 合并后端后必须 fetch + rebase 再测 |
| 改了 `src/` 调 API | 撤回；后端在另一 worktree 改 |
| 在主仓 `video/` 改前端 | 迁移提交到 frontend worktree |
| Node 版本过低 | 使用 Node 20 |