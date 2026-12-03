# 后端 Agent 计划

## 工作区

- **路径**：`G:/工作材料/11.23-11.30/video-wt-backend`（或主仓库旁的 `../video-wt-backend`）
- **分支**：`feat/backend-workbench`（仅此分支写业务）
- **远程**：`origin` → `c4002159/video`，`upstream` → 上游 Java 仓

进入目录后确认：

```bash
git status -sb
git branch --show-current   # 应为 feat/backend-workbench
```

## 允许与禁止

### 允许修改（默认）

| 范围 | 说明 |
| --- | --- |
| `src/main/java/**` | Controller、Service、Agent、Orchestrator、Client 等 |
| `src/main/resources/**` | `application.yml`、prompts、静态配置 |
| `src/test/java/**` | 单元 / 集成 / `VideoTaskWorkflowFunctionalTests` |
| `.gitignore` | 仅在与后端产物、本地数据相关时 |

`src/` 已包含测试与配置，**不要**把范围理解成「只有 main/java」。

### 禁止

- 任何 `frontend/**` 改动
- 在 `main` 上直接提交业务
- 提交 `target/`、`docker-data/`、密钥、`.env` 等（见 `AGENTS.md`）

### 需主控协调（勿在 feature 分支擅自改）

`pom.xml`、`docker/**`、`.github/**`、根目录 `README.md` / `AGENTS.md`。若依赖版本或容器定义阻塞开发，在 PR 描述中说明，由主控在 `main` 上 `chore` 合入后再 rebase。

## 必读上下文

优先阅读 `AGENTS.md` 中：

- `WorkflowOrchestratorServiceImpl` 状态机
- 两条工作流阶段差异（商品图 vs 视频素材）
- 对象存储走 `S3StorageService`，禁止业务层写死厂商
- 新增/修改 Java 方法需中文 Javadoc 模板

主流程改动后优先跑：

```bash
mvn -Dtest=VideoTaskWorkflowFunctionalTests test
```

## 对前端的契约义务

修改 REST 路径、请求/响应字段、任务状态枚举或错误码时，在 PR 中增加 **「API 变更」** 小节：

- 接口列表与前后对比
- 是否 breaking（前端是否必须同步改）
- 建议前端联调步骤

未合入 `main` 前，通知前端 Agent 勿假设新字段已存在。

## 本地开发与联调

```bash
# 仓库根（本 worktree）
mvn spring-boot:run
```

默认端口 **8080**。前端在另一 worktree 用 `npm run dev`（8002）联调；未起后端时前端会提示连接失败（见 `frontend/src/main.tsx`）。

未配置 Ark / S3 时使用 mock，适合门禁与功能测试。

## 合并前本地门禁（必做）

在 **worktree 根目录** 依次执行，均需成功：

```bash
git diff --check
mvn test
mvn package -DskipTests
```

工作流 / 编排类改动，在 PR 说明中附上：

```bash
mvn -Dtest=VideoTaskWorkflowFunctionalTests test
```

（CI 当前跑全量 `mvn -B test`，已包含上述用例时请写明。）

## 推送与 PR

```bash
git fetch origin
git push -u origin feat/backend-workbench
```

- 目标分支：`main`
- 标题示例：`feat(orchestrator): 支持视频素材分镜回写`
- 合并优先级：**本分支先于 `feat/frontend-workbench` 合并**
- 合并条件：本地门禁通过 + GitHub Actions CI 全绿

合并完成后告知前端 Agent：`origin/main` 已更新，可 `git fetch origin && git rebase origin/main`。

## 合并后自检（可选，主控）

```bash
mvn clean package -DskipTests
```

确认前端 dist 拷贝到 `static/` 无报错（依赖当时 `main` 上的 `frontend/` 与 `pom.xml`）。

## 常见失误

| 问题 | 处理 |
| --- | --- |
| 在 `video/` 主仓误改业务 | 改回并只在 backend worktree 提交 |
| 改了 API 未写 PR 说明 | 补文档并通知前端 rebase 后改 `frontend/` |
| Windows 下 git 报 ownership | 配置 `safe.directory`（见主控计划） |
| 测试依赖 ffmpeg | 本地安装 ffmpeg；CI 已安装 |