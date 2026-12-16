# DeepAgents-4.1-执行环境-工具

Deep Agents = LLM + Agent Runtime + 一堆可调用 Tool。

- Tool分三部分:
  1. Custom Tools: 你自己写工具
  2. MCP Tools: 工具来自外部 MCP Server
  3. Built-in Harness Tools: Deep Agents 自带工具
     - ① 文件系统
     - ② Shell: 执行 Shell 命令(仅沙盒环境)。

❗Custom Tools: 一个特别重要的点：Deep Agents 自动推断 Tool Schema

不是 LLM 调用工具，而是 Agent Runtime 根据 LLM 的 Tool Call 去执行工具。

MCP 本质上是一个标准化的 Tool 接入协议。工具和agent解耦。

## list_tools() 是“发现工具”,不是执行

```bash
@mcp.tool()
      ↓
注册到 MCP Server
      ↓
Server 暴露 Tool
      ↓
Client list_tools()
      ↓
获取 Tool 定义 # 包含 Tool 的名字、描述、参数 Schema
```

`list_tools()` 读取的是 MCP Server 已经注册并暴露的 Tool 定义（name/description/inputSchema），不是运行时反射 Python 源码。@mcp.tool() 在注册阶段完成 schema 生成与注册。

@tool：注册工具 → list_tools()：发现工具 → call_tool()：执行工具。

## Harness Tools 是 Deep Agents 为 Agent 提供的“执行能力”

```bash
                         Deep Agent
                              │
                        Agent Runtime
                              │
        ┌─────────────────────┼──────────────────────┐
        │                     │                      │
        ▼                     ▼                      ▼
      Model                 Tools                  State
     思考/决策               执行能力
                              │
          ┌───────────────────┼───────────────────────────┐
          │                   │                           │
          ▼                   ▼                           ▼
       Custom Tools       MCP Tools                    Harness Tools
         业务函数          外部服务生态                    Agent自身能力
                                                          │
                                     ┌────────────────────┼───────────────┐
                                     ▼                    ▼               ▼
                                Filesystem(虚拟FS)             Shell          可选的 task 委派入口
                                ls/read/write/...      execute
```

## Multimodal Tool Outputs：工具不一定只能返回字符串

## “执行链路”的完整调用顺序

```text
LLM Tool Call
  → Agent Runtime 解析
  → Middleware（Skills / Permissions / Compression）
  → Policy Wrapper（权限检查）
  → Tool（filesystem / custom / MCP / shell）
  → Backend（State / Filesystem / Store / Custom / Composite）
  → 具体存储介质
  → 结果（或拒绝/审批）返回 LLM
```

## 三类 Tool 的失败语义

| Tool 类型                 | 失败时行为                                 | 是否可被 Permissions 保护     |
| ------------------------- | ------------------------------------------ | ----------------------------- |
| Custom Tools              | 由你实现决定；建议返回结构化错误而非 raise | ❌ 不自动保护                 |
| MCP Tools                 | 由 MCP Server 返回错误                     | ❌ 不自动保护                 |
| Built-in Filesystem Tools | Backend 返回错误信息给 LLM                 | ✅ 受 Permissions 约束        |
| Shell / Sandbox execute   | 依赖执行环境                               | ❌ Permissions 不覆盖任意命令 |
