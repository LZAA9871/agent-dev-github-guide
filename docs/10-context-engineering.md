# 10. Effective context engineering（Anthropic）—— 上下文是有限预算

- 出处：[anthropic.com/engineering/effective-context-engineering-for-ai-agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- 前置：同作者的 Building effective agents（见第 9 篇）

## 核心命题：context rot

**上下文越长，模型对其中信息的召回越差**，这不是 bug 而是结构性的：Transformer 的注意力两两相关，n 个 token 就有 n² 对关系，token 越多，每一对分到的"注意力预算"越少。所以他们把上下文当成**有限资源**来管，而不是"能塞就塞"。

一句话准则：**找到能产出好结果的最小上下文**（smallest possible set of high-signal tokens）。

## 应当放进上下文的东西

- **系统提示**：极度清晰、分区（背景/规则/输出格式），不要堆"最佳实践大礼包"；给具体例子比给抽象要求有效。
- **工具**：工具定义本身就是上下文开销。工具越多越该精简描述、按需暴露（呼应第 13 篇代码执行方案）。
- **示例**：少量、多样、贴近真实输入，别放一堆同质样例。
- **消息历史**：这是最容易失控的部分。

## 四种运行时策略

| 策略 | 做法 | 代价 |
|---|---|---|
| Compaction（压缩） | 接近上限时总结历史，保留架构决策、未解问题、关键文件路径，丢掉冗余工具输出 | 有信息损耗，需要保留"续接点" |
| 结构化笔记 | 让 agent 把进度写到上下文外的文件（TODO、决策日志），需要时再读回 | 需要设计文件格式与读写时机 |
| 子 agent 架构 | 每个子 agent 用独立上下文窗口探索，只把浓缩结论回传主 agent | 协调成本；结论质量取决于任务描述 |
| 即时检索（just-in-time） | 不预先把文档读进来，只留**轻量标识**（路径、URL、查询语句），用时再取 | 依赖工具可靠性；要求模型会"找" |

**混合**才是常态：CLAUDE.md 之类的少量常驻约束 + glob/grep/读取工具按需取文件，比把所有代码塞进 prompt 稳得多。

## 与 RAG 的关系

传统 RAG 是"推理前预先检索"，即时检索是"推理中按需取"。后者把"检索什么"的判断交给模型，适合探索型任务；前者适合问题明确、延迟敏感的场景。工程上通常两者并存。

## 和第一部分的关系

第 5 篇 Open WebUI 做的会话裁剪、第 8 篇 Mem0 做的记忆裁剪、第 6 篇 RAGFlow 的召回控制，都是这条原则的不同实现面。理解 context rot，才能判断"该加记忆还是该减记忆"。

**一句话**：上下文不是仓库，是工作台 —— 台面越乱，手越慢。
