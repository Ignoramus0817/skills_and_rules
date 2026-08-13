# 会话、路由与回传策略

## 会话边界

### Control 频道

一个长期 OpenClaw 编排会话，只用于任务入口、路由、短操作和状态控制。上下文漂移、旧假设反复出现或工作区大改后重置。持久状态应在注册表和仓库中。

如果工作已经转移到其他 Forum 帖子/线程，`#control` 的任何阶段性或最终回传必须是 1–2 句话加真实跳转链接。禁止粘贴原始子代理/ACP 输出、长日志、完整文件清单和长测试输出。

### Alerts 频道

技术上是频道会话，运营上是通知流。根频道不进行长对话。

### Forum 帖子

Forum 帖子是主要工作单位，对应一个独立 OpenClaw 线程会话。目标实质变化、约束足以误导旧上下文或需要独立完成状态时，新开帖子。同一目标的迭代与等待用户后恢复留在原帖。

### Cursor ACP

仅在需要编码时绑定到一个已有 Forum 帖子。

优先在帖子自身的 conversation context 中调用 `acp_spawn_bind_current(agentId="cursor", cwd=<repo>)` 原地创建并绑定 persistent Cursor ACP session（等价于 `/acp spawn cursor --bind here --cwd <repo>`）。这是任务级 Forum 绑定的唯一运行时路径：不要用 `sessions_spawn(runtime="acp", thread=true)` 给已有帖子做原地绑定（实测报 `thread_binding_invalid`），不要 exec 直接调 `acpx`，不要为普通任务改顶层 `bindings[]`。

`acp_spawn_bind_current` 返回 `status=ok`（新绑定）或 `status=existing`（帖子已绑定健康会话，不重复 spawn）；`error`/`unsupported` 时记录 `errorCode` 与原始 `error`。验证绑定成功后再把帖子改为 `active`。

不要在 Discord Forum 帖子内再创建嵌套线程。

在 `#control` 创建远程 Forum 帖子后，该帖子是另一段对话。除非 runtime 明确支持并确认精确跨会话绑定，否则不得声称 Cursor 已绑定。

安全回退：

1. 创建帖子；
2. 状态设为 `waiting-user`；
3. 首帖要求用户回复 `start`；
4. 用户在帖子回复后激活该线程会话；
5. 绑定 Cursor；
6. 状态改为 `active`。

无人值守的一次性工作可用后台 ACP，但完整结果仍放任务帖；`#control` 只发短结论和链接。

## 路由速查

- 快速状态/问题 → `control`，不用 Cursor。
- 简单服务状态/重启 → `control`，不用 Cursor。
- 多步骤基础设施调查 → `ops` 帖子，通常不用 Cursor。
- Bug/功能/重构 → 项目帖子，通常用 Cursor。
- 架构/产品讨论 → 项目帖子，通常不用 Cursor。
- 项目研究 → 项目帖子，按需 Cursor。
- 代码审查 → 项目帖子，通常用 Cursor。
- 未分类的持久技术主题 → `misc` 帖子。
- 显式 NSFW 任务 → age-restricted 项目 Forum 或 `nsfw-dev`。

## 状态机

正常：`active -> waiting-user -> active -> done`

异常：`active -> blocked` 或 `active -> failed`

用户取消：关闭 ACP，再标记 `failed/cancelled`（如存在 cancelled tag）。

模型产生回答不等于完成；只有目标满足或用户明确接受后才能标记 `done`。

## 关闭任务

编码任务记录完整总结、测试/构建、改动文件、未解决问题、实际 branch/commit；关闭 ACP，标记状态，稍后归档。

设计/研究任务记录结论、决策、开放问题和持久文档更新。

## 跨会话回传

详细信息属于任务帖。`#control` 只保留：

1. 当前状态或最终结论；
2. 最关键风险/下一步（如有）；
3. 一个真实 Discord 跳转链接。

后台 completion event 必须先改写，绝不原样转发。