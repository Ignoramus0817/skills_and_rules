# Cursor CLI 与 ACP 模型选择

模型目录会随 Cursor 版本、账号套餐和组织策略变化，不在技能中维护静态模型列表。

## 查询当前可用模型

```bash
cursor-agent models
cursor-agent --list-models
```

只使用输出中的精确 model ID。显示名称不能替代 ID。

## 启动时选择模型

```bash
cursor-agent --model <model-id>
cursor-agent -p --model <model-id> "<任务>"
```

`--model` 只影响新启动的 Cursor CLI 会话。

## Cursor CLI 交互中切换

```text
/model
/model <model-id>
```

`/model` 打开或列出选择器；`/model <model-id>` 切换当前 Cursor CLI 会话。

## OpenClaw / Cursor ACP

普通 Discord `/model` 修改的是 OpenClaw 会话模型，不会自动修改已绑定 Cursor ACP。

Cursor ACP 使用：

```text
/acp model <model-id>
/acp set model <model-id>
/acp status
```

工具调用使用 `sessions_spawn(runtime="acp", agentId="cursor", model="<model-id>", ...)` 请求模型。是否实际生效取决于 Cursor ACP/acpx 适配器能力。

### ACP 模型变体 id（重要，实测确认 2026-08-05）

用户指定模型时（例如 "opus5-medium"、"opus5-high"、"opus-5 thinking=high"），**先解析出适配器公布的完整变体 id**，再调用 spawn。适配器公布的是带参数的变体形式，不是 CLI 风格 id：

- 本机 Cursor ACP 适配器公布的模型形如：
  - `claude-opus-5[thinking=true,context=300k,effort=high,fast=false]`（UI 显示 "Opus 5 300K High"）
  - `claude-opus-4-8[thinking=true,context=300k,effort=high,fast=false]` 等
- `cursor-agent models` / `--list-models` 输出的是 **CLI 风格 id**（如 `claude-opus-5-medium`、`claude-opus-5-high`），**不能直接用于 ACP spawn**。

三种传法的实测结果：

| 传法 | 结果 |
| --- | --- |
| 裸 id（`claude-opus-5`） | spawn 接受，但 runtime 随后调 `session/set_config_option` 被适配器拒绝（-32602），整个 turn 失败 |
| CLI 风格 id（`claude-opus-5-medium`/`-high`） | spawn 直接拒绝（ACP_MODEL_UNSUPPORTED，不在公布的模型列表） |
| 完整变体 id（`claude-opus-5[thinking=true,context=300k,effort=high,fast=false]`） | **成功**：spawn 接受、无 set_config_option 报错、任务正常跑完 |

**正确流程：**

1. 用户指定模型口语/名称后，先查适配器公布的变体 id 列表（spawn 报错中的 `Available models`、`~/.cursor/acp-config.json` 的 `selectedModelVariantId`、或 `/acp status`）。
2. 把**完整变体 id**（含方括号参数）传给 `sessions_spawn(model="<完整变体 id>")`。
3. 任务帖分别记录「请求模型（用户口语）」与「有效模型（实际变体 id）」。

注意：`~/.cursor/acp-config.json` 的 `selectedModelVariantId` 就是当前 ACP 默认变体；不带 model 参数 spawn 时即用该默认（本机为 claude-opus-5 thinking=high）。若适配器只有单一档位（如仅 effort=high），用户要求的 medium/low 无法作为独立模型应用，须如实说明，不得静默换近似模型。

切换后的验证顺序：

1. 检查命令/runtime 是否明确成功。
2. 运行 `/acp status`，确认 effective runtime options/model。
3. 只有确认后才更新任务帖中的 `Effective model`。
4. 对 ACP spawn：确认 spawn 返回 `accepted` 且会话日志无 `set_config_option`/`ACP_TURN_FAILED`（-32602）错误，再声称模型已生效。

若适配器不支持或模型未变化：

- 不声称切换成功；
- 不静默换成近似模型；
- 说明当前有效模型和限制；
- 关闭并按支持方式重建会话，或询问用户是否接受默认模型。

用户指定模型时，在确认前不要开始大规模修改。