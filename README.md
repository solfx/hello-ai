# hello-ai

## 这个项目是怎么来的

这个项目源自一个简单的请求：在 Multica 平台上向 AI Agent 提出一个任务——“在用户目录 `my-project` 下创建一个项目 `hello-ai`，建一个 GitHub 仓库，把代码提交上去”。

仓库本身没什么花哨的内容，它只是一个起点，一个被 AI Agent 一手搭建并推送上线的 “Hello, AI” 时刻。

### 诞生过程

1. 用户在 Multica 中创建了一个 issue（[SOL-9](https://github.com/) 在 Multica 工作区中），描述了上述需求。
2. Multica 把任务派发给一个本地编码 Agent（No.1 CC）。
3. Agent 在 `~/my-project/hello-ai` 下初始化了一个 git 仓库，写下这份 README，作为整个项目目前唯一的内容。
4. Agent 用 `gh` CLI 在 GitHub 上创建了远端仓库，并把首个 commit 推送上去。

### 项目内容

目前为止：只有这一份 README。
未来会变成什么？还没决定——它先以“它是怎么来的”的样子存在着。

---

由 AI Agent 自动创建。
