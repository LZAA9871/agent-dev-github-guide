# 14. 12-Factor Agents（humanlayer）—— 生产级 agent 的工程约束

- 出处：[github.com/humanlayer/12-factor-agents](https://github.com/humanlayer/12-factor-agents)
- 定位：借 12-factor app 的形式，给"能上生产的 agent"划边界

## 核心论点（也是最反直觉的）

看遍生产环境里跑得好的 agent，它们的共同点不是"更自主"，而是：**大部分逻辑是确定性代码，只在关键决策点插入一次 LLM 调用**。

框架很少出现在生产里。原因是框架把控制流、上下文、状态都收走了，而这三样恰恰是你要为业务定制、要调试、要审计的东西。

## 12 条

| # | 原则 | 直白解释 |
|---|---|---|
| 1 | Natural language to tool calls | 自然语言输入最终要变成结构化调用，别让模型"自由发挥"输出 |
| 2 | Own your prompts | prompt 必须是你的代码里的字符串，不是框架配置文件里的黑盒 |
| 3 | Own your context window | 你能精确控制每一轮放什么进去，而不是框架决定 |
| 4 | Tools are just structured outputs | 工具调用本质是结构化输出 + 你写的执行器，可以直接造，不必依赖框架 |
| 5 | Unify execution state and business state | 别搞两套状态机（agent 的 step 状态 + 业务状态），会不同步 |
| 6 | Launch / Pause / Resume with simple APIs | 长任务要能暂停、恢复、人工介入，接口要简单到能塞进队列 |
| 7 | Contact humans with tool calls | 需要人确认时，走工具调用而不是硬编码的"等待输入"分支 |
| 8 | Own your control flow | 循环、分支、重试由你的代码掌控，模型只提议下一步 |
| 9 | Compact errors into context | 错误要压成简洁文本回灌上下文，而不是整段堆栈淹没历史 |
| 10 | Small, focused agents | 一个 agent 只做一件事，比"全能 agent"可靠得多 |
| 11 | Trigger from anywhere | 能从 webhook、队列、cron、CLI 触发，别绑死在一个聊天框里 |
| 12 | Make your agent a stateless reducer | `(state, event) → newState`：每次运行不依赖内存里的隐式状态，可重放、可测试 |

## 第 12 条为什么最重要

一旦 agent 是"无状态 reducer"，就自动获得：可重放（复现 bug）、可测试（给定 state+event 断言输出）、可水平扩展（任一进程都能接着跑）、可审计（事件流就是日志）。反之，把状态散在内存和闭包里，线上出问题只能靠猜。

## 和框架派的分歧

Anthropic 那篇说"框架会隐藏 prompt，先用 API 直接写"；这篇更进一步：**框架该给你的应该是可观测性与部署，而不是控制流**。这也是为什么 LangGraph 这类"图编排"框架在变重之后，很多人又退回到自己写循环。

## 和第一部分的关系

第 7 篇 OpenHands 的 event stream 架构、第 2 篇 OpenAI Agents SDK 的 session/tracing，都是第 5/12 条的实践。第 4 篇 n8n 则是第 11 条（从任何地方触发）的极致产品化。

**一句话**：把 agent 当"带 LLM 调用的普通后端服务"来写，而不是当"会思考的黑盒"来供着。
