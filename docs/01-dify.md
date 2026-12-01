# 1. Dify —— 学 AI 应用工程落地

- 仓库：[langgenius/dify](https://github.com/langgenius/dify)
- 快照（2026-12-01）：★162,217 · fork 25,618 · open issues 634 · Discussions 4,316 帖 · 创建 2023-04-12
- 许可：NOASSERTION（基于 Apache 2.0 的 Dify 开源协议，带商用限制条款 —— 自建对外提供服务前必须读 LICENSE）

## README：它解决什么痛点

一句话：**把"调大模型"从写脚本变成"搭应用"**。

做 AI 应用最烦的不是调 API，而是这些事反复重写：会话与上下文管理、知识库上传解析与检索、变量在节点间传递、多模型路由、发布成 API/网页、以及上线后的日志与观测。Dify 把这些做成了平台内置能力，README 的 Key features 本质是"你本来要自己写的 6 个模块"。

核心链路（记住这条，读代码就不会迷路）：

```
应用（Chatflow / Workflow / Agent）
   → 编排画布上的节点（LLM / 知识检索 / 代码 / HTTP / 工具 / 条件分支 / 迭代）
   → 节点间以变量（variable）传递上下文
   → 发布为 WebApp / API / 嵌入组件
```

护城河不是模型，是 **workflow DSL + 变量系统 + 发布链路**：应用能被导出、复用、版本化，才谈得上"从 demo 到生产"。

## Releases：迭代重心在哪

按时间倒序看最近几个版本，反复出现的关键词是 **tracing / observability**，其次是 **Agent 与 workflow 的互相调用**：

| 版本 | 时间 | 重点 |
|---|---|---|
| 1.20.0 | 2026-11-18 | trace 导出到任意 OpenTelemetry collector；知识库安全加固 |
| 1.19.0 | 2026-11-04 | 嵌套 workflow 的 tracing：workflow 调 Workflow Tool 时能追踪进去 |
| 1.18.0 | 2026-10-23 | Agent 可以路由 workflow；应用包可移植（portable app packages）；Agent Knowledge 可选开启 |
| 1.17.1 | 2026-09-10 | 内置 Weaviate 的自建部署必须分阶段升级（破坏性变更预警） |
| 1.17.0 | 2026-08-25 | Agent 支持 E2B 沙箱执行代码、Home 快照、Skill 管理 |
| 1.16.0 | 2026-07-17 | Dify Agent（Beta）新形态 |

读出来的**方向**：

1. **从"编排"转向"可观测"**。功能已经够多了，现在卖的是"出问题能查"。这也是所有 LLMOps 平台的必经阶段。
2. **Agent 与 Workflow 在合流**，不是二选一：Agent 负责开放式决策，Workflow 负责确定性步骤，两者互相调用（1.18 的 Agent 路由 workflow 就是明确信号）。
3. **自己托管 vs 云端的差异在收窄**，但每次大版本都有"自建升级要小心"的警告（1.17.1 的 Weaviate、1.14.2 的安全补丁）—— 自建方的运维成本是真实成本。

## Issues / Discussions：真实问题与隐藏需求

最吵的几类（按评论数）：

- **#40680 关键词检索对父子分块（parent-child chunks）静默返回空**（13 评论）。最危险的一类 bug：不报错、不返回结果，用户以为"知识库没内容"。→ 检索链路的空结果必须有可观测信号。
- **#40874 Agent 模式上传的文件在 UI 不显示、构建时 file 变量失效**（12 评论，标记 1.16.1）。→ 多模态输入在"Agent 形态"下还没打通。
- **#32679 Qwen3.5 的 reasoning 内容显示问题**。→ 推理模型的 thinking 字段怎么呈现，是这一代产品的通病（Open WebUI 也在为它加开关）。
- 长期债类：**#33092 用 pydantic 替换 json.load**、**#45584 换 sqlalchemy engine** —— 两条都 22 评论，属于"团队想还但一直没还"的架构债。

Discussions 里 4,316 帖，最常见的三类：模型供应商配置踩坑（OpenAI-API-compatible 的两个字段填错）、自建部署报错、以及大量 Show & Tell 的第三方 Agent 方案。

## 学习重点（建议动手顺序）

1. 先只读 `api/` 下的 workflow 执行器：一个节点怎么拿到上游变量、怎么落库。这是整个平台的心脏。
2. 再看 `web/` 的画布数据结构：前端保存的 DSL 长什么样（决定你能不能二次开发）。
3. 最后看知识库的 chunk 与召回参数（`top_k`、rerank、父子分块），配合 #40680 理解"静默失败"从哪来。
4. 别学它的前端组件库，那是脚手架，不是知识。

**一句话**：Dify 值得学的是"能力如何被拼装并被治理"，不是"怎么调模型"。
