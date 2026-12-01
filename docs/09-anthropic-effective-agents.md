# 9. Building effective agents（Anthropic）—— workflow 与 agent 的分界线

- 出处：[anthropic.com/engineering/building-effective-agents](https://www.anthropic.com/engineering/building-effective-agents)，2024-12
- 类型：官方工程博客（一手经验，非论文）

## 它要解决什么

社区把"Agent"当万能词用，导致大量项目为了显得先进而引入自主循环，最后既贵又不可控。这篇的核心贡献是把两件事**分开命名**：

- **workflow**：LLM 与工具按**预定义代码路径**编排，谁调谁、调几次由代码决定。
- **agent**：LLM 自己**动态决定**过程与工具使用，代码只提供循环和工具。

判据不是"先不先进"，而是**任务能否被预先分解**。能分解就别上 agent。

## 最小的原子：augmented LLM

一切模式都由同一个原子拼出来——一个 LLM + 检索 + 工具 + 记忆，并且这些能力由模型自己调用来获取。先把这一层做对（工具文档、参数校验、错误回传），上面才有意义。

## 五种 workflow 模式（可直接照抄的骨架）

| 模式 | 结构 | 什么时候用 |
|---|---|---|
| Prompt chaining | 串行多步，中间插程序化检查点 | 任务能干净地切成固定子步骤，宁可慢也要每步可验 |
| Routing | 先分类，再分派到专门的处理分支 | 输入类型差异大，各类型有专属 prompt/工具/模型 |
| Parallelization | 分段并行（sectioning）或多次投票（voting） | 子任务独立；或需要多视角提高置信度 |
| Orchestrator-workers | 一个编排者动态拆子任务，分给 worker 再汇总 | 子任务数量与形态无法预先确定（如跨文件改代码） |
| Evaluator-optimizer | 一个生成、一个评审，循环到通过 | 有明确评价标准且迭代确实能提升（如文学翻译） |

注意 **orchestrator-workers 与 agent 的差别**：前者仍由代码掌控"拆—分—收"的结构，只是子任务内容动态；后者连"要不要再拆一轮"都交给模型。

## 三条落地原则

1. **保持简单**。能用单次调用解决就别搭 workflow，能用 workflow 就别上 agent。
2. **显式展示计划**。把 agent 的中间步骤、计划打印出来，用户才能信任、你才能调试。
3. **精心设计 ACI（agent-computer interface）**。工具文档要像给新人写 onboarding：输入格式、边界情况、与其他工具的差异。这是投入产出比最高的一环，比换模型更有效。

## 关于框架的警告

框架（LangChain/LangGraph 等）能快速起步，但会**把底层 prompt 和响应藏起来**，出问题时你只能猜。建议先用模型 API 直接写，几十行就能跑通一个 agent 循环；确实需要持久化、多租户时再引入框架，并且要能穿透到 prompt 层。

## 两个被点名的场景

- **客服**：工具调用与知识库检索结合，成功标准是"解决率"，不是"回答得像"。
- **编码 agent**：可用自动化测试验证，反馈信号客观，因此可以放心给更大自主权；SWE-bench Verified 就是这种可验证性的产物。

## 和第一部分的关系

第 2 篇（OpenAI Agents SDK）里的 handoff/guardrail 本质是 workflow 模式的产品化；第 1 篇 Dify 的画布就是"让非程序员拼 workflow"。读完这篇再回看它们，会明白哪些能力是必需的、哪些只是包装。

**一句话**：先问"这任务能不能被写成代码路径"，能就别让它自主。
