---
name: "expert-consult"
description: "Expert escalation: recommend stronger-model advice on low-confidence/high-impact judgments; mandatory per-use user approval; advisory-only, no auto-execute."
---

# expert-consult (Expert Consultation / Expert Escalation)

当主 Agent 遇到复杂、低置信度、高影响或值得独立复核的问题时，主动建议咨询更强的专家模型；但任何专家模型调用都必须在执行前获得用户的明确批准。专家咨询只提供 **advisory opinion**，绝不自动执行专家提出的操作。

## 1. 适用范围 / 何时建议咨询专家

主 Agent 应优先自行调查和解决问题。仅在以下情况建议升级：

- 对重要技术判断置信度较低
- 已进行合理调查但问题仍无法解决
- 存在多个竞争性解释，现有证据不足以区分
- 架构、设计或技术选型会产生较大的后续成本
- 需要对 Cursor / coding agent 结果做高质量独立复核
- 需要非常深入的代码、系统设计或复杂推理
- 多个文档、代码、日志或来源之间存在冲突
- 用户明确要求“找强模型看看”“问专家”“再找一个模型复核”
- 其他主 Agent 判断明显值得使用昂贵模型的情况

不要因为普通问题频繁升级。建议专家之前，先完成合理范围的本地方案：

- 本地信息收集
- 代码 / 日志 / 配置检查
- 文档阅读
- Web 搜索（如果适用）
- 自己的初步分析

专家用于解决**剩余的不确定性**，而不是替代主 Agent 的基础工作。

## 2. 强制用户审批（核心门槛）

任何专家模型调用之前，必须获得用户针对本次咨询的明确批准。在真正调用前，向用户提供简洁的 **Expert Consultation Proposal**，至少包含：

- 推荐模型 + Provider
- 为什么值得咨询
- 准备问专家的核心问题
- 准备发送给专家的上下文范围

示例：

> 建议进行一次专家咨询：
> 模型：Claude Fable 5｜Provider：OpenRouter
> 原因：当前有两个可能的架构方案，现有证据不足以确定哪一个更可靠，希望进行独立技术复核。
> 咨询问题：在以下约束下，方案 A 和方案 B 哪一个更合理？是否存在遗漏的风险？
> 准备发送：DESIGN.md 相关部分、当前实现摘要、关键代码片段、已发现的问题、主 Agent 当前判断。
> **是否允许本次专家咨询？**

发出申请后，**停止并等待用户回复**。

只有明确表达同意（例如：可以 / 同意 / 问吧 / consult it / go ahead）才允许执行。以下情况**一律不算批准**：

- 用户没有回复
- 用户回答了另一个问题
- 之前曾批准过专家咨询
- 用户只表示“这个问题很复杂”
- 推测用户可能会同意

每次批准：
- **仅允许一次专家调用**
- **仅限当前明确描述的任务**
- **仅限批准的模型**，或用户明确允许的替代模型

默认不存在永久授权。

## 3. Provider 与模型选择

专家模型优先通过 OpenRouter 调用（使用当前 OpenClaw 已配置的 OpenRouter provider）。模型池可扩展，不要写死成只能调用特定模型。

推荐（按任务类型）：
- **General / architecture / deep reasoning**：`openrouter/openai/gpt-5.6-sol`（系统架构、复杂推理、Research、多方案比较、技术决策、独立 reviewer）
- **Coding / implementation / software engineering**：`openrouter/anthropic/claude-fable-5`（大型代码库分析、implementation/code review、debugging、design-to-code verification、软件工程方案）
- **NSFW 相关**：`openrouter/x-ai/grok-4.5` 或 `openrouter/anthropic/claude-opus-4.6`（gpt-5.6 与 fable-5 可能拒答的问题）

不要机械按分类选择：根据任务实际推荐最合适的模型，并在审批信息中说明选择理由。

## 4. 调用方式

优先使用 OpenClaw 原生的子 Agent / session 能力，即支持 model override 的 `sessions_spawn`（`runtime="subagent"` + `model="<别名或 provider/model>"`）。主 Agent 保持当前默认 backbone，**不要**为咨询而永久切换主 Agent 模型。

流程：

```
Main Agent
→ 判断需要专家
→ 收集上下文（compact Expert Context Package）
→ 向用户申请审批
→ 用户批准
→ spawn expert session with model override
→ 获取专家意见
→ Main Agent 综合分析后再给最终结论
```

若当前 OpenClaw 版本/配置下 `sessions_spawn` 无法可靠实现 model override，先调查官方支持的最佳实现方式，采用最简单可靠方案；**不要**在非必要情况下自己实现一套新的模型 API client。

## 5. Expert Context Package

不要默认把完整聊天历史、完整 repository 或大量无关信息发给专家。调用前由主 Agent 生成 compact expert context package，推荐结构：

- **Task**：用户当前真正需要解决的问题
- **Relevant Context**：仅包含专家判断所需的信息
- **Evidence**：代码 / 日志 / 配置 / 设计文档 / 测试结果 / 搜索结果，尽量附精确来源（file path、line number、command output、URL / doc reference）
- **Current Analysis**：主 Agent 当前判断
- **Uncertainty**：哪些已确定、哪些不确定、为什么需要专家
- **Expert Question**：明确、可回答的问题（避免“你怎么看？”，例如“基于下面的设计要求和实现证据，REQ-4 应判定为 PARTIAL 还是 COMPLETE？请指出决定性证据和可能遗漏。”）

## 6. 专家返回后：验证与综合

专家意见不是最终答案。收到 response 后：

1. 检查专家是否正确理解上下文
2. 与本地代码、日志、文档和其他证据交叉验证
3. 必要时指出专家意见中的错误或不确定之处
4. 综合专家意见与自己的分析
5. 再向用户给出最终结论

不要简单“Fable 说 XXX，所以答案是 XXX”，而应表达为“专家倾向于 X，主要依据是 A/B；我重新检查代码后，A 可确认，但 B 与当前实现不完全一致，因此我的最终判断是……”

## 7. 咨询权限与执行权限严格分离

用户批准“咨询 Claude Fable 5”只意味着：允许把本次描述的上下文发送给该模型并获得意见。**不意味着**允许修改代码、git commit/push、删除文件、修改数据库、修改系统配置、安装软件、执行危险 shell、自动采用专家方案。专家提出的任何后续操作仍必须遵守 OpenClaw 原本的权限与审批机制。禁止“批准咨询 → 专家建议破坏性操作 → agent 自动执行”这类行为。专家咨询永远是 advisory。

## 8. 防止专家调用失控

- 普通问题优先由主 Agent 自己解决
- 不要连续为同一问题调用多个昂贵模型，除非用户另外批准
- 专家第一次回答不理想时，不得自动发起第二次昂贵调用
- follow-up expert call 同样需要再次批准
- 尽量先提供主 Agent 自己的调查结果，再提出升级建议
- 便宜方法能可靠解决时，不要建议昂贵咨询

如果 OpenRouter 能方便获取价格或估算调用规模，可在审批消息里给出简短成本提示；不能可靠估算则不要编造费用。

## 9. 与其他 Skill 的关系

Expert Consult 不负责 Skill 搜索（那是 Capability Discovery 的职责）。

- Capability Discovery：“我有没有合适的工具 / Skill 来完成这个任务？”
- Expert Consult：“现有能力都使用后，这个判断是否值得找更强模型做独立分析？”

典型流程：

```
用户任务 → 主 Agent 分析 → Capability Discovery（需要时）→ 使用 Skill/Tool/Cursor 调查
→ 发现剩余重大不确定性 → Expert Consultation Proposal → 用户批准 → Expert
→ 主 Agent 验证并综合 → 用户
```

## 10. 新增初始化清单（验收检查项）

新环境首次配置此 skill 时，按以下顺序自查并回报：

1. 创建/修改了哪些文件
2. expert-consult skill 路径
3. 是否修改 AGENTS.md 或其他全局策略文件
4. OpenRouter 当前是否已配置
5. GPT-5.6 Sol 与 Claude Fable 5 能否被当前 OpenClaw 识别
6. 用什么机制实际调用专家模型
7. 用户审批在哪一步发生
8. 如何保证一次批准不会被复用
9. 演示一个“建议咨询专家但尚未真正调用”的模拟流程

**未获用户批准前，不要实际调用 gpt-5.6-sol 或 claude-fable-5 做测试。**
