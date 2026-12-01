# 13. Code execution with MCP（Anthropic）—— 工具太多时的另一种连接方式

- 出处：[anthropic.com/engineering/code-execution-with-mcp](https://www.anthropic.com/engineering/code-execution-with-mcp)，2025-11
- 关键词：token 降幅最高 98.7%

## 问题：MCP 的两种 token 泄漏

MCP 默认模型是"客户端把**所有**工具定义塞进上下文，每次调用与结果都过一遍模型"。于是有两处必然浪费：

1. **工具定义开销**：接 5 个 server、上百个工具，光是 schema 就够吃几千 token，而且每次请求都要带。
2. **中间结果开销**：从 Google Drive 拿 2 小时会议 transcript，再写给 Salesforce——**同一份数据在上下文里走了两遍**，多烧约 5 万 token；更大就爆窗口，模型还会在"复制粘贴"时抄错。

## 方案：把 MCP server 呈现为代码 API

不把工具当 function call 暴露，而是生成一棵文件树：

```
servers/
  google-drive/getDocument.ts
  salesforce/updateRecord.ts
  ...
```

每个文件里是一个薄包装：

```ts
export async function getDocument(input: GetDocumentInput) {
  return callMCPTool('google_drive__get_document', input);
}
```

agent 写一段代码，在**沙箱里**调用这些函数，只把最终需要看的结果 `console.log` 出来：

```ts
const rows = await gdrive.getSheet({ sheetId: 'abc123' });
const pending = rows.filter(r => r.Status === 'pending');
console.log(pending.length, pending.slice(0, 5));
```

10000 行进上下文 → 变成 5 行进上下文。

## 四个附带收益

| 收益 | 机制 |
|---|---|
| 渐进式披露 | 模型按目录结构按需读工具定义，而不是开局全量加载；也可以给 `search_tools` 按关键词+详细级别查 |
| 上下文高效的结果处理 | 过滤、聚合、join 都在沙箱里做，不要把原始数据搬进模型 |
| 更强的控制流 | 循环、条件、重试、轮询用代码写，不用把每次迭代都变成一次 tool call |
| 隐私与状态 | 敏感字段可在沙箱内 tokenize 后再进模型；中间结果可落文件跨步骤复用，还能把写好的脚本沉淀成"技能" |

## 代价（文中承认的）

- 需要**沙箱**：执行任意代码意味着隔离、资源限制、超时。
- 需要**代码执行工具本身**：读写文件、跑命令、看输出，这些又变成新的 ACI 设计问题。
- 不是所有模型都擅长"先写代码再调"而不是"直接调工具"，需要评测。

## 和第一部分的关系

第 1 篇 Dify 的"代码节点"、第 7 篇 OpenHands 的沙箱执行，都是同一思路的局部实现。这篇把它推到了极致：**当工具数量超过某个阈值，工具调用的范式本身就成了瓶颈**。

**一句话**：工具少的时候给工具；工具多的时候给一个能调工具的编程环境。
