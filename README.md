# Agent 开发必看：8 个开源项目 + 10 篇一手方法论

> **第一部分**是 8 个开源项目的深读（工程长什么样）；**第二部分**是 10 篇一手方法论文献（为什么这么设计）。两部分互为参照：先看产品再读原则，或者反过来都行。

> 不是"收藏就完事"的清单。每个项目都按三个面拆了一遍：
> **README 讲它解决什么痛点、核心链路怎么走** → **Releases 看迭代重心和方案在往哪偏** → **Issues/Discussions 挖线上真实 bug 和用户没说出口的需求**。
>
> 数据快照：2026-12-01（星数/Issue 数为当日 GitHub API 实测值，会一直变，看趋势别看绝对值）。

## 第一部分：8 个开源项目速览

| # | 项目 | 星数 | 一句话定位 | 学习重点 | 笔记 |
|---|---|---|---|---|---|
| 1 | [langgenius/dify](https://github.com/langgenius/dify) | ★162,217 | 可视化拼装 Agentic 工作流 + RAG 的 LLMOps 平台 | 能力如何被"拼装"成可上线的应用：工作流编排、知识库、多模型接入 | [docs/01-dify.md](docs/01-dify.md) |
| 2 | [openai/openai-agents-python](https://github.com/openai/openai-agents-python) | ★30,969 | 轻量多 Agent 框架（handoff / guardrail / tracing） | 标准 Agent 结构的"最小正确实现"，避免堆功能 | [docs/02-openai-agents-sdk.md](docs/02-openai-agents-sdk.md) |
| 3 | [nashsu/llm_wiki](https://github.com/nashsu/llm_wiki) + [Astro-Han/karpathy-llm-wiki](https://github.com/Astro-Han/karpathy-llm-wiki) | ★22,017 / ★2,842 | 让 LLM 增量维护一个持久 wiki（Karpathy "LLM wiki" 概念的工程实现） | 知识产品的底层形态：从"每次检索"到"持续编译" | [docs/03-llm-wiki.md](docs/03-llm-wiki.md) |
| 4 | [n8n-io/n8n](https://github.com/n8n-io/n8n) | ★212,704 | Fair-code 工作流自动化 + 原生 AI 节点 | Agent 怎么"把事情做完"而不只是回答 | [docs/04-n8n.md](docs/04-n8n.md) |
| 5 | [open-webui/open-webui](https://github.com/open-webui/open-webui) | ★159,949 | 自托管的统一 AI 聊天前端 | 对话层交互与上下文管理的完整产品面 | [docs/05-open-webui.md](docs/05-open-webui.md) |
| 6 | [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | ★94,989 | 深度文档解析 + 可溯源检索的 RAG 引擎 | 幻觉是怎么被工程手段压下去的 | [docs/06-ragflow.md](docs/06-ragflow.md) |
| 7 | [OpenHands/OpenHands](https://github.com/OpenHands/OpenHands) | ★94,674 | 能跑在沙箱里的代码 Agent 平台 | 复杂任务 Agent 的容错、权限与安全边界 | [docs/07-openhands.md](docs/07-openhands.md) |
| 8 | [mem0ai/mem0](https://github.com/mem0ai/mem0) | ★69,840 | Agent 的长期记忆层 | 记忆的写入策略、冲突消解与上下文裁剪 | [docs/08-mem0.md](docs/08-mem0.md) |

> 关于第 3 项：Karpathy 没有官方 `llm-wiki` 仓库（`karpathy/llm-wiki` 返回 404）。这里取的是该概念的两个真实实现：桌面应用 `nashsu/llm_wiki`，以及 Agent Skills 形态的 `Astro-Han/karpathy-llm-wiki`。

## 推荐学习顺序（和清单顺序不同）

```
Dify → Open WebUI → n8n → RAGFlow → Mem0 → OpenAI Agents SDK → OpenHands → llm-wiki
```

这个顺序的逻辑：**先看产品形态（能用的东西长什么样）→ 再看工程细节（检索/记忆）→ 再看抽象（框架）→ 最后看复杂系统（代码 Agent）→ 收束到知识沉淀（wiki）**。反过来先读框架容易只记住 API，不知道为什么要这么设计。

## 每个项目怎么读（三步法）

1. **README**：只看两件事 —— 它替用户省掉了什么麻烦（痛点），以及从输入到输出的最短链路（核心链路）。跳过 badge、Star History、赞助商。
2. **Releases**：按时间倒序看最近 8–10 个版本，找**反复出现的词**（比如 dify 最近的 "tracing"、mem0 的 "profile"、open-webui 的 "agents"）。反复出现 = 团队当前的重心；突然消失的能力 = 方案在收缩。
3. **Issues / Discussions**：按评论数倒序拿"最吵的问题"，按时间倒序拿"最新冒出来的问题"。前者是长期设计债，后者是当前版本的回归 bug。Discussions 里的 `Ideas` / `Q&A` 分类，往往就是下一代功能的候选池。

详见 [docs/00-reading-method.md](docs/00-reading-method.md)。

## 目录

```
docs/
  00-reading-method.md      读开源项目的通用方法（三面 + 提问清单）
  01-dify.md                工作流编排 / RAG / 多模型
  02-openai-agents-sdk.md   多 Agent 抽象：handoff、guardrail、session、tracing
  03-llm-wiki.md            知识库"持续编译"路线 vs RAG
  04-n8n.md                 自动化链路 + AI 节点
  05-open-webui.md          对话层产品化
  06-ragflow.md             文档解析与可溯源检索
  07-openhands.md           代码 Agent 的沙箱与审批
  08-mem0.md                记忆层：抽取、去重、冲突、裁剪

  09-anthropic-effective-agents.md  workflow 与 agent 的分界线
  10-context-engineering.md         上下文预算与 context rot
  11-multi-agent-research.md        多 agent 的适用边界与失败模式
  12-writing-tools.md               为 agent 设计工具
  13-code-execution-mcp.md          MCP 的代码执行方案
  14-12-factor-agents.md            生产级 agent 的 12 条约束
  15-chip-huyen-agents.md           agent 失败模式分类学
  16-memgpt.md                      虚拟上下文管理
  17-react.md                       推理与行动交错
  18-how-to-build-an-agent.md       400 行最小 agent
  19-easyeda-pcb-design.md          嘉立创 EDA：CLI 设计流程与自动布线
```

## 第二部分：10 篇一手方法论速览

| # | 资料 | 出处 | 一句话结论 | 笔记 |
|---|---|---|---|---|
| 9 | Building effective agents | Anthropic · 2024-12 | 能写成代码路径的，就别交给模型自主 | [09](docs/09-anthropic-effective-agents.md) |
| 10 | Effective context engineering | Anthropic · 2025-09 | 上下文是有限预算，越长召回越差（context rot） | [10](docs/10-context-engineering.md) |
| 11 | Multi-agent research system | Anthropic · 2025-06 | 多 agent 只在"可并行的广度检索"上划算 | [11](docs/11-multi-agent-research.md) |
| 12 | Writing tools for agents | Anthropic · 2025-09 | 给 agent 写工具 ≠ 给开发者写 API | [12](docs/12-writing-tools.md) |
| 13 | Code execution with MCP | Anthropic · 2025-11 | 工具太多时，给一个能调工具的代码环境 | [13](docs/13-code-execution-mcp.md) |
| 14 | 12-Factor Agents | humanlayer | 生产 agent ≈ 确定性代码 + 关键点插 LLM | [14](docs/14-12-factor-agents.md) |
| 15 | Agents | Chip Huyen · 2025-01 | 先量化"在哪一类上失败"，再谈行不行 | [15](docs/15-chip-huyen-agents.md) |
| 16 | MemGPT | arXiv 2310.08560 | 上下文窗口不是内存上限，是缓存大小 | [16](docs/16-memgpt.md) |
| 17 | ReAct | arXiv 2210.03629 | 推理与行动交错，才谈得上纠错 | [17](docs/17-react.md) |
| 18 | How to Build an Agent | Thorsten Ball · 2025-04 | 「LLM + 一个循环 + 足够的 token」，400 行 | [18](docs/18-how-to-build-an-agent.md) |
| 19 | EasyEDA Pro CLI PCB workflow | EasyEDA 官方 GitHub 示例 | 用结构化 CLI 驱动从原理图到制造文件的流程；关键步骤必须回读、检查并人工核对电气正确性 | [19](docs/19-easyeda-pcb-design.md) |

### 这 10 篇怎么读

```
18（最小循环，祛魅）
 → 17（这个循环为什么有效）
 → 9（什么时候不该用循环，改用 workflow）
 → 14（要上生产，得加哪些约束）
 → 15（怎么系统地评估失败）
 → 10（上下文怎么管）
 → 16（上下文管理的理论极限）
 → 12（工具有多重要，怎么设计）
 → 13（工具多到爆炸时的解法）
 → 11（什么时候该拆成多个 agent）
```

先读 18 和 17，是因为**你得先有一个能跑的东西**，后面的原则才有落点。直接从 9 或 14 开始，容易变成背教条。

### 两部分对照：同一件事的"原则版"和"实现版"

| 主题 | 原则（第二部分） | 实现（第一部分） |
|---|---|---|
| 上下文管理 | 10 context engineering · 16 MemGPT | 05 Open WebUI 裁剪 · 08 Mem0 记忆 |
| 检索与知识 | 10 即时检索 vs 预检索 | 06 RAGFlow · 03 llm-wiki |
| 编排与自主度 | 09 workflow/agent 分界 · 14 自有控制流 | 01 Dify · 04 n8n |
| 工具设计 | 12 writing tools · 13 code execution | 01 Dify 插件 · 02 Agents SDK |
| 多 agent | 11 适用边界 | 02 handoff · 07 OpenHands |
| 可靠性与评估 | 15 失败模式 · 14 无状态 reducer | 07 沙箱与审批 · 02 tracing |

## 一句话结论

8 个项目拼起来是一条完整的产品链路：
**交互层（Open WebUI）→ 编排层（Dify / n8n）→ 检索层（RAGFlow）→ 记忆层（Mem0）→ 知识层（llm_wiki）→ 执行层（OpenHands）→ 抽象层（OpenAI Agents SDK）**。

10 篇文献拼起来是一条完整的**决策链**：
**先问要不要自主（9）→ 要自主就管好上下文（10、16）→ 上下文靠工具获取，所以工具要设计（12）→ 工具太多就换代码执行（13）→ 需要铺开信息面才拆多 agent（11）→ 上线前用确定性代码收住控制流（14）→ 最后按失败模式做评估（15）→ 而这一切的起点只是一个循环（17、18）**。

产品链路告诉你"缺哪个零件"，决策链告诉你"这个零件该不该装"。两条都过一遍，比按星级刷一遍有效得多。
