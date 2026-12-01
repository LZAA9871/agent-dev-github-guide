# 18. How to Build an Agent（Thorsten Ball）—— 400 行代码祛魅

- 出处：[ampcode.com/how-to-build-an-agent](https://ampcode.com/how-to-build-an-agent)，2025-04-15
- 一句话原文：**"It's an LLM, a loop, and enough tokens."**

## 它想证明什么

看 agent 改文件、跑测试、遇错重试，会觉得背后一定有玄机。作者的观点：没有玄机。核心就是一个循环 + 四个工具，不到 400 行 Go（大部分是样板），一晚上能写完。Amp 好用是"elbow grease"（大量细节打磨），不是秘密架构。

## 结构

```
1. 定义工具（read_file / list_files / edit_file / bash）
2. while true:
     response = model(messages, tools)
     把 response 追加进 messages
     if response 没有 tool_call: break
     for each tool_call: 执行 → 把结果作为 tool_result 追加进 messages
3. 输出最终文本
```

就这些。没有规划器、没有状态机、没有反思模块——**推理发生在模型的 token 里，不在你的代码里**。

## 四个工具的设计要点（真正的手艺在这）

- `read_file`：带行号返回，否则模型改不动文件；截断要有提示。
- `list_files`：给目录树，让模型自己找路，不要一次把全仓库塞进去。
- `edit_file`：**用"旧串→新串"替换**而不是整文件重写，省 token 且降低破坏性；匹配失败要报清楚。
- `bash`：让模型自己跑测试、看报错——这是 agent 能自我纠错的关键，也是风险最高的地方（需要沙箱/审批）。

## 读这篇的正确姿势

不要把它当成"教程"，当成**基线**。你自己写的 agent 如果比这 400 行复杂十倍却没更可靠，多出来的复杂度就是负债。

同时要清楚它**没解决**什么：上下文超窗、长任务持久化、并发、权限、多用户、成本控制。这些正是第一部分那些项目存在的理由。

## 和第一部分的关系

这篇是"最小可运行 agent"，第 7 篇 OpenHands 是"最小可运行 agent + 生产必需的一切"。两者的差集，就是"从 demo 到产品"要补的清单：沙箱、事件持久化、审批、多模型、观测。

**一句话**：循环很简单，难的是让它在一万次真实运行里不出事。
