# 广告视频工作台改造：主控计划

## 仓库与基线

| 远程 | URL | 用途 |
| --- | --- | --- |
| `origin` | https://github.com/c4002159/video | 团队协作与 PR 合并目标 |
| `upstream` | https://github.com/aiden-liu413/ad-video-gen-java | 只读参考；默认 `master` 尖端为 `6a7ec59` |

功能基线提交：`6a7ec59`（`fix(agent): 解析分镜脚本时长`）。  
当前 `origin/main` 在基线之上包含协作计划与 CI（`docs(ci): add worktree plans and CI checks`）。

克隆后若出现 `dubious ownership`（常见于 Windows 网络盘 / 无所有权记录的卷），在仓库根执行一次：

```bash
git config --global --add safe.directory 'G:/工作材料/11.23-11.30/video'
```

（路径按本机主仓库实际位置替换；各 worktree 路径同理。）

## `main` 分支职责

- **允许**：已合并的 `feat/*` PR、计划书（`docs/plans/`）、CI（`.github/workflows/`）、与协作相关的少量 `docs` / `chore`。
- **禁止**：未经 PR 直接在 `main` 上写业务代码（`src/`、`frontend/src/` 等）。
- **说明**：`AGENTS.md`、`README.md`、`git规范.md` 属于全仓约定。worktree 分支原则上不修改它们；确需更新时由主控在 `main` 上单开 `docs` PR，或双方约定由一方在合并序列最后一次 PR 中附带。

## 工作树布局

主仓库（协调与合并用，不在此写业务）：

`G:/工作材料/11.23-11.30/video` → 分支 `main`

| 角色 | 绝对路径 | 分支 | 默认允许修改 |
| --- | --- | --- | --- |
| 后端 Agent | `G:/工作材料/11.23-11.30/video-wt-backend` | `feat/backend-workbench` | `src/**`、`.gitignore` |
| 前端 Agent | `G:/工作材料/11.23-11.30/video-wt-frontend` | `feat/frontend-workbench` | `frontend/**` |

相对路径写法（相对于主仓库根 `video/`）：`../video-wt-backend`、`../video-wt-frontend`。

### 目录边界与灰色地带

- 后端 **不** 改 `frontend/`；前端 **不** 改 `src/`。
- 以下文件影响联调或打包，**默认不在 feature 分支直接改**。确有需要时先与主控对齐，通常用 `chore` 小 PR 合入 `main`，再让双方 `git fetch origin && git rebase origin/main`：
  - `pom.xml`（含 `frontend-maven-plugin`、静态资源拷贝）
  - `docker/`、`README.md` 中的环境说明
  - `.github/workflows/`
- 后端 API / DTO 变更只发生在 `src/` 内，但 **必须在 PR 中写明接口契约变化**（路径、字段、状态枚举），供前端在 rebase 后对齐。

## 开工前必读

各 Agent 在各自 worktree 第一次改代码前阅读（只读，不在 feature 分支随意改）：

1. `README.md` — 双工作流与本地 mock 行为
2. `AGENTS.md` — 结构、状态机、UI 与测试约定
3. `git规范.md` — 提交与 PR 标题格式

## 本地环境（联调）

| 依赖 | 版本 / 说明 |
| --- | --- |
| JDK | 17（`.java-version`、`pom.xml`） |
| Maven | 3.9+ |
| Node.js | 20（与 CI 一致；上游 README 写 20.18.x） |
| ffmpeg | 系统 `PATH` 或 `FFMPEG_BINARY` |
| 可选 | `ARK_API_KEY`、S3 密钥；未配置时使用 mock，可跑通主流程 |

联调默认：

```bash
# 终端 1 — 后端 worktree 根目录
mvn spring-boot:run

# 终端 2 — frontend/
npm run dev
```

- 后端：`http://127.0.0.1:8080`
- 前端 Dev：`http://localhost:8002`（`vite.config.ts` 代理 API 到 8080）

一体化验证（接近发布物）：在仓库根 `mvn clean package`（会构建前端并拷贝到 `static/`）。**合并门禁仍以各 Agent 计划中的命令为准**；全量打包可在后端合并后、前端合并前由主控抽查一次。

## Git 与 PR 流程

1. 在对应 worktree 开发，提交遵循 `git规范.md`（如 `feat(advideo): …`、`fix(frontend): …`）。
2. 推送功能分支：`git push -u origin feat/backend-workbench` 或 `feat/frontend-workbench`。
3. 向 `origin/main` 提 PR；**禁止** force-push `main`。
4. PR 描述至少包含：变更摘要、验证命令、API/状态机影响、UI 截图（前端）、是否依赖另一方已合并内容。
5. **仅当** PR 上 GitHub Actions CI 全绿 + 本地门禁通过后，主控合并。

### 合并顺序（硬规则）

```text
feat/backend-workbench  → main   （先后端）
        ↓
前端 worktree: git fetch origin && git rebase origin/main → 联调
        ↓
feat/frontend-workbench → main   （再前端）
```

后端未合并前，前端可提前开发，但 **提 PR 前必须 rebase 到最新 `origin/main`**，避免基于过期 API。

## CI（与本地对齐）

触发：指向 `main` 的 **pull_request**（直接 push `main` 不跑该 workflow，仍应用 PR 合入）。

| Job | 命令 | 说明 |
| --- | --- | --- |
| Backend tests | `apt ffmpeg` + `mvn -B test` | Java 17 |
| Frontend build | `npm ci && npm run build` | `frontend/`，Node 20 |

CI **不** 执行 `mvn clean package`；本地合并前后端仍须 `mvn package -DskipTests`（见后端计划）。  
工作流改动、仅文档 PR 也会跑全量 CI——接受为统一门禁。

## 冲突与回滚

- 同一路径不应由两端同时修改；若 rebase 冲突，**禁止**用整文件覆盖对方目录；拆分为本侧目录内解决，必要时主控介入。
- 禁止使用 `git reset --hard` / `git checkout --` 丢弃他人未提交改动（见 `AGENTS.md`），除非用户明确要求。

## 计划书维护

- 协作规则变更：在 **主仓库 `main`** 上修改 `docs/plans/*.md`，`docs(ci):` 或 `docs:` 提交并经 PR 合入。
- 各 feature worktree 在开始新阶段前执行：`git fetch origin && git rebase origin/main`，以同步最新计划与 CI。

## 验收目标（改造期）

- 商品图 / 视频素材两条工作流在 mock 或真实密钥下可端到端跑通。
- 分镜与选片顺序符合 `AGENTS.md`（`shotId` 自然序、RUNNING 遮罩规则）。
- 合并后主仓 `main` 上 CI 对后续 PR 持续有效。