---
name: "design-implementation-review"
description: "评估代码库是否完整实现 DESIGN.md / SPEC.md / plan 文档预期内容（design-implementation vs spec 合规审计）"
---

# Design-Implementation Review

目标：给定一个软件项目及其设计文档（DESIGN.md / SPEC.md / plan / PRD），判断当前代码库是否已完整实现设计文档预期的内容，并对每个要求给出可追溯的、证据支撑的判定。

底层方法论源自 Trail of Bits `spec-to-code-compliance`：文档说明系统"应该"做什么，代码决定它"实际"做什么。两者之间的每个 gap 要么是未实现、要么是不一致，而判定并定位它正是本 skill 的工作。

## When to Use

你同时拥有：描述预期行为的设计/规格文档 + 应当实现它的代码库。最典型是评估一个功能/模块/重构是否按设计完整落地。

## When NOT to Use

- 没有设计文档、只凭代码推断需求的场景——没有可核对的对象，需求与代码互相印证等于没核对。
- 通用 bug 排查——本 skill 只找"设计与实现不一致/未落地"这一类问题。
- 不是用来改进文档本身（虽然产出会列出文档需要修正的点）。

## 核心不变量（HARD RULES）

1. **这是一个 review/audit skill**：默认不得修改项目代码、不 push、不部署、不跑迁移。只读分析并产出报告。
2. 只有用户**明确要求修复**问题时，才进入 `implementation/fix workflow`（此时另行遵守仓库 AGENTS.md 的编码委托与安全红线）。
3. 每项结论都必须附证据（file:line、文档引用、验证方法），禁止"看起来应该实现了"这种无锚点表述。

## 工作流

### Step 0 — 建立基线（先读文档，再读代码）

- 定位设计文档：`DESIGN.md`、`SPEC.md`、`PLAN.md`、`PRD`、`docs/` 下的规格；确认哪份是权威文档（client 写的 / 发布出去的 / 被审计的那份）。
- 确认仓库当前状态：`git status`、当前分支/commit、工作区是否有未提交改动。报告应注明评估所基于的 commit 或改动范围。
- 建立代码库结构认知：模块/包划分、入口点、路由/接口注册表、数据模型与迁移目录。

### Step 1 — Requirement Extraction（需求抽取）

把设计文档拆解成**单独可核对的 requirement**。每个 requirement 应当：

- 可独立验证（一个句子/一小段一个 requirement，不要糊成一大坨）。
- 引用原文 + 章节号：`> "...原文引用..." > — DESIGN.md §3.2`。
- 标出规格强度：`必须(MUST)` / `应该(SHOULD)` / `可选(MAY)` / 路线图项(roadmap)。MUST 未落地是缺陷；roadmap 项未落地不是缺陷，两者在报告里必须区分。
- 需要时把需求"翻译"成可查找的实现形态（原文档的词 ≠ 代码的词，要一并记录同义词/等价表达）。

建议用类似 "RC-<n>" / "REQ-<n>" 的编号给每个 requirement 编 ID，后面所有判定都引用这个 ID。

### Step 2 — Requirement-to-Code Alignment（需求→代码对齐）

对每个 requirement，逐个回答四个问题（沿用原 skill 的四问）：

1. 这个需求对实现**要求了什么**（restate 成足够具体、可以去找的属性；点名涉及的量/实体及其来源）。
2. 它**应该在哪里被强制**（enforcement 藏在哪：函数体、中间件、装饰器、路由注册、DB 约束/迁移、基类/模板、调用方…）。
3. 是否在**每一条路径**上被强制（不能只看那条大家都测的路径）。
4. 如果找不到，**是否已经找遍了所有可能藏身之处**（同义词、宏、基类、调用方、构建配置）。

#### 扩展检查维度（每个 requirement 都要系统性扫一遍，涉及才写，不涉及则注明 "N/A"）

- **functional implementation** — 核心功能是否按设计实现，逻辑是否成立。
- **integration/wiring** — 模块/组件是否真实接上（服务注册、依赖注入、路由挂载、事件/消息订阅），还是只定义了没接。
- **configuration** — 配置项/环境变量/常量是否按设计提供并生效，是否有默认值/生效分支。
- **API/interface** — 接口签名、入参/出参、返回码、协议是否与设计一致；调用方是否按该契约使用。
- **persistence/schema/migration** — 数据模型、表/集合、migration、约束是否落地并一致。
- **error handling** — 错误路径是否处理（错误码、回滚、用户可读信息、日志）。
- **edge cases** — 边界条件（空输入、越界、并发、超时、极端值、未初始化）是否覆盖。
- **tests** — 是否有针对该需求的测试；测试是否真正断言了需求，而不是空壳/只测 happy path。
- **TODO/stub/mock/incomplete implementation** — 是否有 TODO/FIXME/抛 NotImplementedError/脚手架代码/被 mock 掉的真实逻辑。
- **runtime verification where feasible** — 在可安全执行范围内（不破坏环境）用测试/脚本/本地运行验证行为，记录验证方法与结果。

### Step 3 — Evidence-Based Verification & Reverse Code-to-Spec Analysis

- 每个判定必须有**证据链**，而不只是引用文件名。
- **反向分析（reverse code-to-spec）**：代码里有、但没有任何文档提到的东西，记录为 `EXTRA_IMPLEMENTATION`（额外实现/未文档化约束）——它现在能跑，但没人记录有东西依赖它，属于潜在回归点。
- 对每个 requirement 记录：**Searched**（搜了什么词、命中几个、其中哪些无关）——这是让 `MISSING`（不存在）判定的可信度立得住的唯一方式。`0 hits` 和 `6 hits 但全在测试里` 都是证据；"我找了但没有"不算。

### Step 4 — Independent Verification of Divergences（分歧独立验证）

对每个被判为 DIVERGED / PARTIAL 的疑似分歧：

- 让**未参与该判定的另一遍核对**去尽量推翻它：一遍重读代码，一遍重读文档，谁被推翻就降级/丢弃。
- 分歧若是"确认的"（两遍独立核对都成立），进入报告；若是"未验证的"，在报告里标注 `unverified` 而不是当作确认结论。
- 判定严重度用后果说话（参考 DIVERGENCE_RUBRIC）：Critical（外部不可信方可触发、资金/控制流被文档禁止地移动）/ High（同一类但被门控：需特权角色或非常规状态，或只在没人测的路径上缺失）/ Medium（后果依赖未成立前提）/ Low（无行为后果，属文档漂移）。

### Step 5 — 生成报告

输出目录：`implementation-review/`（评估时相对当前仓库或指定的项目根，创建或写入该目录）。

#### 主报告 `implementation-review/REPORT.md`

顶部（最前面）必须给出：

- **Overall completion estimate** — 总体完成度估算（如"约 72%，MUST 需求中 15/20 完全实现"）。
- **COMPLETE / PARTIAL / MISSING / DIVERGED / NOT_VERIFIED** 数量统计。
- **blockers** — 阻断项（阻止该项目达成设计目标的核心缺口）。
- **highest-risk gaps** — 最高风险缺口（结合严重度与影响范围排序）。

随后是每个 requirement 的详细判定，再之后是 **Requirement Traceability Matrix**（见 Step 6）。

#### 每个 requirement 的导出文件 `implementation-review/requirements/REQ-<n>.md`

每个 requirement 一个文件，节序固定、以 `---` 分隔：

```markdown
## REQ-03 — <需求简述>

> "<原文引用>"（原样引用，标章节）
> — DESIGN.md §3.2  [规格强度: MUST]

**Verdict:** COMPLETE  · confidence: high  · severity: n/a（或 Critical/High/…）

**Verification method:** 静态读码 / 运行测试 / 运行时验证(命令与结果) …

**What this demands of an implementation:** 需求对实现要求的属性，具体到可查找。

**Where enforcement lives:**
​```python
# src/module.py:L45-L52
<对应代码>
​```
- 它检查什么、对什么检查。
- 哪些路径到达它，哪些没有。

**Paths walked:**
- `handle_order` → `_validate_amount`: 标准路径到达 L48 的校验。 ✓
- `handle_order` → `_validate_amount`: 特例分支在 L41 直接返回，未校验。 ✗ — 缺口。

**Searched:**
- `validate` → 3 hits：L24 声明、L57 调用、L84 另一个函数
- `amount` → 5 hits，无其他边界检查
- 路由/中间件注册表 → 该 handler 未挂载校验中间件
- …

**Supporting evidence / Missing pieces:**
- 已实现：…
- 缺失：…（具体到缺什么、缺哪条路径）

**Open questions:**
- …
```

### Step 6 — Requirement Traceability Matrix（需求追溯矩阵）

在 `REPORT.md` 末尾（或独立 `implementation-review/TRACEABILITY.md`）生成矩阵，每行一个 requirement，列大致为：

| REQ | 需求(引用+章节) | 维度覆盖 | Verdict | 对应代码 file:line | 缺失项 | 严重度 | 置信度 | 验证方法 |

矩阵要与逐 requirement 报告完全一致（同 verdict、同 file:line），方便快速浏览与验收。

## 判定枚举（每个 requirement 归类为以下五选一）

- **COMPLETE** — 需求在相关所有路径上都被完整实现（含测试覆盖、无 stub/TODO 阻路）。
- **PARTIAL** — 部分实现：常见路径成立、某条路径缺失，或实现了一半（通常是报告里最严重的信号）。
- **MISSING** — 完全未实现；判定必须附带 Searched 记录（在哪找过、搜了什么、结果如何）才可信。
- **DIVERGED** — 实现与设计不一致（不符合规格 / 强过规格但违背 / 语义偏离），需标注是哪边错了（代码错 → 缺陷；文档错 → 文档待修，仍算 finding）。
- **NOT_VERIFIED** — 无法在当前证据下判定（需求太模糊无法核对 / 独立验证双方都失败 / 超出本次可读范围），必须说明为什么无法判定。这也可能是对**文档本身**的 finding（太含糊以至于没人能问责）。

另外独立记录 **EXTRA_IMPLEMENTATION**：代码存在而文档完全未提及的行为/约束/接口。

## 每项结论必须包含的字段

无论哪个 verdict，每条结论都必须给出：

- **原始设计文档引用**（原文 + 章节）
- **对应代码 file:line**（或明确声明"未找到对应实现"并附搜索记录）
- **supporting evidence**（证据：代码片段、搜索记录、运行输出）
- **missing pieces**（缺失项，MISSING/PARTIAL 必填）
- **confidence**（高/中/低）
- **verification method**（静态读码 / 运行测试 / 运行时验证 / 无法验证）

## 报告写作纪律

- 每个 claim 要么带 file:line，要么落在 Open Questions。
- 把"函数每条路径都走一遍"，不只走成功路径。
- 删掉模糊词："大概/看起来/应该" 都要变成带行号的 claim 或 open question。
- 用 open question 收尾是完整的分析；写下来但从不追问的 open question 不是。
- 一个被 3 行代码强制的要求就用 3 行确认；深度放在分支、调用链、enforcement 缺失处。
- 禁止编造证据。找不到的就说 Searched 记录了什么、结果是什么。

## Output 位置与命名

- 主报告：`implementation-review/REPORT.md`
- 逐 requirement：`implementation-review/requirements/REQ-<n>.md`
- 追溯矩阵：`implementation-review/TRACEABILITY.md`（或 REPORT.md 末尾一节）

## Implementation / Fix Workflow（仅当用户明确要求修复时）

默认只审计。若用户明确要求修复问题，则：

1. 先汇报审计结论，让用户指定要修的范围与优先级。
2. 之后按仓库 AGENTS.md 的编码委托与安全红线执行（核对 cwd、git status、新建 branch、跑测试、不 push 除非批准）。
3. 修复后补充：已改文件清单、测试结果、剩余风险。

## 参考

本 skill 的方法论源自 Trail of Bits `spec-to-code-compliance`（保留其 requirement extraction / requirement-to-code alignment / evidence-based verification / reverse code-to-spec analysis / 分歧独立验证），并扩展了项目级设计文档审计维度。
