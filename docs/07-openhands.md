# 7. OpenHands —— 学代码 Agent 开发

- 仓库：[OpenHands/OpenHands](https://github.com/OpenHands/OpenHands)（原 All-Hands-AI/OpenHands，已迁移）
- 快照（2026-12-01）：★94,674 · fork 12,714 · open issues 662 · 创建 2024-03-13 · MIT

## README：它解决什么痛点

一句话：**让 AI 真的去改代码，而不是给你一段代码**。

代码 Agent 的难点从来不是生成，而是：在哪儿执行（沙箱）、能碰什么（权限）、改错了怎么办（回滚/自检）、跑多久（长任务）。README 的 Quickstart 直接按"隔离级别"分了四条路：

1. 不用沙箱（本地直接跑，最快最危险）
2. 单个 Docker 沙箱
3. 多个 Docker 沙箱（并行任务）
4. 从源码跑

核心链路：

```
用户任务
  → Agent（规划 / 工具调用：读写文件、执行命令、浏览）
  → 沙箱（Docker 容器 / 远程 runtime / 云端）
  → 观察结果（stdout、diff、测试输出）
  → 循环直到完成 → 产出 PR / patch
```

README 里还有 "Architecture" 和 "Repository boundaries" 两节 —— 后者很值得看：它明确划了哪些代码属于前端、哪些属于 agent server、哪些属于 runtime，这是大型 Agent 项目能协作的前提。

最新定位已经变成：**跑 OpenHands / Claude Code / Codex / Gemini / Pi / OpenCode / 任何 ACP 兼容 Agent，横跨本地、远程、云端后端**。也就是说它从"一个 Agent"变成了"**Agent 的运行宿主**"。

## Releases：迭代重心在哪

节奏极快：v1.43.0(11-20) → v1.44.0(11-23) → v1.45.0(11-24) → v1.46.0(11-25) → v1.47.0(11-29)，**平均 2–3 天一个 minor**。

这个节奏本身说明：功能已经稳定，现在在**快速铺集成与修边角**。重点方向：

1. **托管多种 Agent**（ACP 协议接入），而不是只跑自己那一个。
2. **Agent Canvas**（可视化会话/任务面板）。
3. **后端抽象**：local / docker / remote / cloud 统一接口。

## Issues / Discussions：真实问题与隐藏需求

- **#9689 [EPIC] Open the closed hands**（31 评论）→ 社区在推"开放更多内部能力/插件点"，说明扩展性是当前最大诉求。
- **#7752 允许选择多个 Git 仓库**（roadmap 标签，大量赞同）→ 真实工作里一个任务经常跨仓库，单仓库模型不够用。
- **#16601 分析同意（analytics consent）弹窗反复出现** → 隐私合规与体验的小摩擦被长期放大。
- **#14014 把 GitHub Actions 固定到不可变 SHA**（安全）。
- 最新一批 bug：GitHub worker 模板卡在 "Before ..."、本地后端显示 Disconnected、**`X-Forwarded-For` 不能被客户端伪造**（安全修复）、用量面板丢了缺价提示。

**隐藏需求**：多仓库、可插拔、可审计。代码 Agent 一旦进企业，**权限与审计**比智能程度更重要。

## 学习重点

1. 读 runtime 抽象：local / docker / remote 怎么用同一套接口（这是它能接多种后端的根）。
2. 读工具的权限边界：文件读写限制在 workspace 内？命令执行怎么隔离？网络访问怎么控？
3. 读"观察 → 下一步"的循环：上下文怎么裁剪（命令输出经常几万行，全塞进去必爆）。
4. 读失败恢复：命令超时、容器挂了、patch 冲突怎么处理。
5. 读 Repository boundaries：一个多语言大仓库怎么划分职责。

**一句话**：代码 Agent 的竞争力在**沙箱与容错**，不在模型。
