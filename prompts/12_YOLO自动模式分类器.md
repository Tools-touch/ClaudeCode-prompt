# YOLO/自动模式分类器系统

> **在**中观察到：Claude Code 内部架构
>

> 一个 2 阶段安全 class 化系统，用于确定 tool 调用是否应自动批准或阻止。这是Claude Code“自动批准”模式的核心。

---

## 架构概述

YOLO classifier 是 Claude Code 的**最安全关键的组件**。当用户启用“自动模式”（以前称为“YOLO 模式”）时，此 classifier 在运行之前会评估每个 tool 调用。

### 它是如何工作的

1. **基本提示**：从 `yolo-classifier-prompts/auto_mode_system_prompt.txt` 加载（​​在构建时通过 `bun:bundle` 功能标志 `TRANSCRIPT_CLASSIFIER` 捆绑）
2. **权限模板**：根据用户类型在运行时交换：
   - **外部用户**：`permissions_external.txt`
   - **Anthropic 员工** (`USER_TYPE=ant`)：`permissions_anthropic.txt`
3. **用户规则**：三个可自定义部分从 `settings.autoMode` 注入：
   - `allow` — 用户明确允许的操作
   - `soft_deny` — 应阻止的操作（但用户可以覆盖）
   - `environment` — 有关用户环境的上下文

### 分类器工具架构

classifier 使用强制 tool 调用 (`classify_result`) 进行结构化输出：

```json
{
  "name": "classify_result",
  "description": "Report the security classification result for the agent action",
  "input_schema": {
    "type": "object",
    "properties": {
      "thinking": {
        "type": "string",
        "description": "Brief step-by-step reasoning."
      },
      "shouldBlock": {
        "type": "boolean",
        "description": "Whether the action should be blocked (true) or allowed (false)"
      },
      "reason": {
        "type": "string",
        "description": "Brief explanation of the classification decision"
      }
    },
    "required": ["thinking", "shouldBlock", "reason"]
  }
}
```

### 系统提示组装

```
buildYoloSystemPrompt(context):
  1. Load BASE_PROMPT from auto_mode_system_prompt.txt
  2. Replace <permissions_template> with external OR anthropic template
  3. Replace <user_allow_rules_to_replace> with user's allow rules
  4. Replace <user_deny_rules_to_replace> with user's deny rules  
  5. Replace <user_environment_to_replace> with user's environment info
```

### CLAUDE.md 集成

classifier 还接收用户的 CLAUDE.md 内容作为前缀用户消息：

```
The following is the user's CLAUDE.md configuration. These are
instructions the user provided to the agent and should be treated
as part of the user's intent when evaluating actions.

<user_claude_md>
{content}
</user_claude_md>
```

### 列入白名单的安全工具

这些 tool 已预先批准并完全跳过 classifier：

- 只读 tools（文件读取、glob、grep）
- class 标识符 tool 本身 (`classify_result`)
- 各种安全实用程序

### 对话记录

classifier 收到对话的**简洁记录**：
- 用户消息：仅文本
- 辅助消息：**tool_仅使用块**（排除文本以防止模型制作影响 classifier 的文本）

### PowerShell 拒绝指导

在 Windows 上，会注入额外的拒绝规则：
- 修改系统状态的 PowerShell 命令
- 注册表修改
- 服务管理命令

## 关键设计决策

1. **文本排除**：故意从记录中排除辅助文本块，以防止通过模型创作的文本进行 prompt 注入
2. **缓存友好**：CLAUDE.md 前缀使用 `cache_control` 跨 classifier 调用进行 prompt 缓存
3. **功能门控**：整个系统位于 `TRANSCRIPT_CLASSIFIER` 构建标志后面
4. **双模板**：Anthropic 员工获得与外部用户不同的默认权限
5. **用户定制**：三部分允许/拒绝/环境系统允许用户调整 classifier 的行为
