# 2. OpenAI Agents SDK —— 学 Agent 架构设计

- 仓库：[openai/openai-agents-python](https://github.com/openai/openai-agents-python)
- 快照（2026-12-01）：★30,969 · fork 5,152 · **open issues 仅 21** · 创建 2025-03-11 · MIT
- 姊妹项目：JS/TS 版 `openai-agents-js`

## README：它解决什么痛点

一句话：**给"多 Agent 协作"一套最小但完整的原语**，让你不用自己发明编排协议。

它明确说自己是 lightweight、provider-agnostic（支持 Responses / Chat Completions，以及 100+ 其他 LLM）。README 的 Core concepts 就是它的全部世界观：

| 原语 | 解决什么 |
|---|---|
| **Agent** | 一个带 instructions + tools 的执行单元 |
| **Handoff** | Agent 之间的控制权转移（不是函数调用，是"换人"） |
| **Guardrail** | 输入/输出侧的校验与拦截，跑在模型之外 |
| **Session** | 跨轮次的对话状态持久化（SQLite 等后端） |
| **Tracing** | 内置链路追踪，一行开关就能看整条调用树 |
| **Tools / MCP** | 函数工具、托管工具、MCP 服务器 |

核心链路：

```
Runner.run(agent, input)
  → 组 prompt + 历史(session)
  → 模型返回 tool_call / handoff
  → 执行工具或切换 Agent（可递归）
  → guardrail 校验
  → 输出 + trace 上报
```

**它最大的价值是"不做"**：没有内置 RAG、没有 UI、没有向量库。它只负责控制流，所以你能看清一个 Agent 系统的最小正确结构。

## Releases：迭代重心在哪

每周都在发，但只看两条线：

- **0.26.x 稳定线**：小步修 bug（11-30 的 v0.26.1、11-24 的 v0.26.0）。
- **1.0.0-alpha 线**（11-20 alpha.1 / 11-23 alpha.2）：这才是方向。

1.0 alpha 的两个 Highlights 值得逐字读：

1. **Codex 作为 opt-in 的执行后端**（`feat/simple-codex`）—— 意味着"Agent 框架"与"编码 Agent"在合流：同一个 Agent 定义可以跑在 API 上，也可以跑在本地编码 Agent 上。
2. **跨轮次恢复会话与待审批动作**（resume conversations and pending approvals）—— 长期运行、需要人类审批的任务，终于能"挂起-恢复"。

读出来的方向：**从"一次 run"走向"可持续运行的会话"**。审批（approval）、恢复（resume）、会话（session）这些词反复出现，说明真实用户在做"跑很久、中途要人拍板"的任务。

## Issues / Discussions：真实问题与隐藏需求

open issues 只有 21 条，但每一条都很"硬"，几乎全是**长会话/多 Agent 的边界条件**：

- **#5453 给 `Agent.as_tool` 的委派加递归深度预算**（15 评论）。→ Agent 互相调用会无限套娃，社区在要"预算"而不是"最大步数"。
- **#5507 Session 的窗口（limit=N）可能从 reasoning 响应的中间开始切**。→ 推理模型的 message 结构不是线性的，简单按条数截断会切坏。
- **#5413 审批决定在 call ID 复用时跨 run 转移**。→ 审批状态必须绑定"这一次调用"，不能只绑 ID。
- **#6245 session ID 含 `:`、`@`、`/` 时沙箱记忆静默不生成**。→ 又一处"静默失败"：路径/ID 清洗没做好，功能悄悄失效。
- **#6215 MCP 服务器收到的凭证在 handoff 时不更新**。→ 换 Agent 不等于换权限，这是安全模型上的真实漏洞。

**隐藏需求**：社区真正想要的是 "Agent 系统的运行时治理" —— 预算、审批、凭证隔离、可恢复。这些在 README 里没有，全在 issue 里。

## 学习重点

1. 精读 `Runner` 的主循环（一次 turn 的完整生命周期），这是全库 60% 的逻辑。
2. 看 handoff 与普通 tool call 在实现上的差别：handoff 是否也走同一个 tool 协议？（这是设计取舍的关键）
3. 看 guardrail 是"并行跑"还是"串行阻塞"，以及失败如何中断。
4. 看 tracing 的 span 结构，直接搬到你自己的系统里。
5. 对照上面 5 条 issue 反思：如果让你设计，怎么避免这些坑？

**一句话**：这是"标准 Agent 结构"的参考实现，适合当骨架抄，不适合当产品用。
