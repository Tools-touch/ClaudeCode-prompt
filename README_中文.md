# Claude Code 系统提示

一个研究项目，探索现代 agentic 人工智能编码助手如何在幕后工作。该存储库包含我们对 prompt 架构、agent 协调模式以及为 Claude Code 等 tool 提供支持的安全机制的最佳理解。

这里的一切都基于行为观察、输出分析、社区讨论和公开共享的信息。这些是重建的近似值，而不是逐字复制。实际实施可能会有很大差异。

## 这个项目是什么

这是对 agentic 编码助手背后的设计模式的教育性深入探讨。我们分析这些系统如何：

- 在运行时组装动态 system prompt
- 协调多个专业子agents
- 安全地分类和自动批准 tool 呼叫
- 通过智能压缩管理上下文窗口
- 处理记忆、技能和用户偏好

目标是帮助人工智能工程师、研究人员和构建者学习这些架构模式并将其应用到自己的项目中。

## 这个项目不是什么

这**不是**任何专有系统的泄漏、转储或直接复制。这里记录的 prompt 是我们基于可观察行为的最佳重建。它们代表了对这些系统可能如何工作的一种解释。

## 记录的模式

### 核心身份

| ＃|图案|描述 |
|---|---------|-------------|
| 01 | [主系统提示](prompts/01_主系统提示词.md) |主控prompt如何由模块化部分动态组装|
| 02 | [简单模式](prompts/02_简洁模式.md) |用于轻量级操作的最小 prompt 变体 |
| 03 | [默认代理提示](prompts/03_默认代理提示词.md) |所有子 agent 继承的基本指令 |
| 04 | [网络风险说明](prompts/04_网络风险指令.md) |授权和禁止行为之间的安全界限|

### 编排

| ＃|图案|描述 |
|---|---------|-------------|
| 05 | [协调器系统提示](prompts/05_协调器系统提示词.md) |具有分阶段工作流程的多工作人员编排 |
| 06 | [队友提示附录](prompts/06_队友提示词补充.md) |多agent 协作的通信协议|

### 专业代理

| ＃|图案|描述 |
|---|---------|-------------|
| 07| [验证代理](prompts/07_验证代理.md) |验证实现的对抗性测试 agent |
| 08 | [探索代理](prompts/08_探索代理.md) |具有无修改约束的只读代码库探索 |
| 09| [代理创建架构师](prompts/09_代理创建架构师.md) |根据需求生成新的 agent 配置 |
| 10 | 10 [状态线设置代理](prompts/10_状态栏设置代理.md) |跨 shells 的终端状态行配置 |

### 安全和权限

| ＃|图案|描述 |
|---|---------|-------------|
| 11 | 11 [权限解释](prompts/11_权限说明器.md) | tool 批准前的风险评估 |
| 12 | 12 [自动模式分类器](prompts/12_YOLO自动模式分类器.md) |用于自主 tool 执行的多级安全 classifier |

### 工具说明

| ＃|图案|描述 |
|---|---------|-------------|
| 13 | [工具特定提示](prompts/13_工具提示词.md) | tool 个体（Bash、Edit、Agent 等）如何描述自己 |

### 实用模式

| ＃|图案|描述 |
|---|---------|-------------|
| 14 | 14 [工具使用总结](prompts/14_工具使用总结.md) |为已完成的 tool 批次生成简洁标签 |
| 15 | 15 [会话搜索](prompts/15_会话搜索.md) |过去对话会话的语义搜索 |
| 16 | 16 [内存选择](prompts/16_记忆选择.md) |为查询上下文选择相关内存文件 |
| 17 | 17 [自动模式批判](prompts/17_自动模式评审.md) |审查用户编写的 classifier 规则 |
| 20 | [会话标题](prompts/20_会话标题.md) |用于会话管理的轻量级标题生成 |
| 29 | 29 [代理摘要](prompts/29_代理总结.md) | sub-agent 的后台进度更新 |
| 30| [提示建议](prompts/30_提示词建议.md) |预测可能的用户后续命令 |

### 上下文窗口管理

| ＃|图案|描述 |
|---|---------|-------------|
| 21 | 21 [紧凑服务](prompts/21_压缩服务.md) |长时间会话的对话总结策略 |
| 22 | 22 [客场总结](prompts/22_离开期间总结.md) |回访用户的简短会议回顾 |

### 动态行为

| ＃|图案|描述 |
|---|---------|-------------|
| 18 | 18 [主动模式](prompts/18_主动模式.md) |带节奏控制的自主后台操作 |
| 23 | 23 [Chrome 浏览器自动化](prompts/23_Chrome浏览器自动化.md) |浏览器扩展集成模式|
| 24 | [内存指令](prompts/24_记忆指令.md) |分层内存加载和覆盖语义|

### 技能模式

| ＃|图案|描述 |
|---|---------|-------------|
| 19 | 19 [简化技能](prompts/19_简化技能.md) |多agent 并行代码审查模式|
| 25 | 25 [Skillify 技能](prompts/25_技能化.md) |基于面试的技能创建工作流程 |
| 26 | 26 [卡住技能](prompts/26_卡住时技能.md) |会话诊断和恢复模式|
| 27 | 27 [记住技能](prompts/27_记住技能.md) |内存组织和提升工作流程 |
| 28 | 28 [更新配置技能](prompts/28_更新配置技能.md) |配置管理模式|

## 建筑观察

### 动态提示汇编

根据我们的分析，system prompt 似乎是通过模块化构建器的管道组装的：

```
Prompt Assembly Pipeline
    |
    |   Cacheable Prefix (stable across sessions)
    |-- Identity and safety instructions
    |-- Permission and hook configuration
    |-- Code style and error handling rules
    |-- Tool preferences and usage patterns
    |-- Tone, style, and output rules
    |
    |   Cache Boundary
    |
    |   Dynamic Suffix (changes per session)
    |-- Available agents and skills
    |-- Memory file contents
    |-- Environment context (OS, directory, git state)
    |-- Language and output preferences
    |-- Active MCP server instructions
    |-- Context window management directives
```

### 安全等级

自动审批系统似乎使用多阶段方法：

1. 具有安全和不安全操作的预定义规则的基本 classifier
2. 用户可配置的覆盖可以扩展或限制默认值
3. 快速的第一步，使用扩展推理作为模糊情况的后备

### 内存层次结构

```
Loading Order (earliest = lowest priority):
    |
    |-- Enterprise/managed configuration
    |-- User global preferences
    |-- Project-level instructions (shared)
    |-- Project rules directory
    |-- Local overrides (private, not committed)
    |
    |   Supports transitive file inclusion
    |   Conditional injection via path-based filtering
```

## 用例

这项研究有助于：

- **人工智能工程师**构建自己的 agentic 编码 tools
- **提示工程师**研究生产级 prompt 架构
- **安全研究人员**了解自主 AI tool 如何管理权限
- **学生和教育工作者**学习多agent系统设计

## 存储库结构

```
claude-code-system-prompts/
    README_中文.md
    prompts/
        01-30 documented patterns (see catalog above)
```

## 免责声明

这是一个独立的研究项目。所有内容均代表我们基于公开可观察行为的分析和近似。该项目不隶属于 Anthropic、不受其认可或与之相关。所有商标均属于其各自所有者。如果任何内容所有者有疑虑，请提出问题，我们将 prompt 次解决。
