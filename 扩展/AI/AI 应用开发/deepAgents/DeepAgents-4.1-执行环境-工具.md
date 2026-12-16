# DeepAgents-4.1-执行环境-工具

Deep Agents = LLM + Agent Runtime + 一堆可调用 Tool。

## 一、 Tool分三部分

1. Custom Tools: 你自己写的业务函数（❗DeepAgents 自动推断 Tool Schema）
2. MCP Tools: 来自外部 MCP Server 的工具（MCP = 标准化的 Tool 接入协议，工具与 Agent 解耦）
3. Built-in Harness Tools: Deep Agents 自带工具
   - ① Filesystem（虚拟文件系统）：ls / read / write / edit / delete / glob / grep
   - ② Shell：execute（执行命令，仅沙箱/本地 Shell 环境）
   - 可选的 task 委派入口（子 Agent）

❗不是 LLM 调用工具，而是 Agent Runtime 根据 LLM 的 Tool Call 去执行工具。

## 二、 MCP：发现、执行 是两件事

`list_tools()` 是 **「发现工具」**，读的是 MCP Server **已注册并暴露**的 Tool 定义（name/description/inputSchema），不是运行时反射 Python 源码；

@mcp.tool() 在注册阶段就生成了 schema。 暴露：Tool 的名字、描述、参数 Schema

`@tool【注册】 → list_tools()【发现】 → call_tool()【执行】`

## 三、完整执行链路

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

## 四、三类 Tool 的失败语义

| Tool 类型                 | 失败时行为                                 | 是否可被 Permissions 保护     |
| ------------------------- | ------------------------------------------ | ----------------------------- |
| Custom Tools              | 由你实现决定；建议返回结构化错误而非 raise | ❌ 不自动保护                 |
| MCP Tools                 | 由 MCP Server 返回错误                     | ❌ 不自动保护                 |
| Built-in Filesystem Tools | Backend 返回错误信息给 LLM                 | ✅ 受 Permissions 约束        |
| Shell / Sandbox execute   | 依赖执行环境                               | ❌ Permissions 不覆盖任意命令 |

> Multimodal Tool Outputs：工具返回值不必只限字符串，可返回图像/结构化数据等多模态内容，供模型继续推理。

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
                                Filesystem(虚拟FS)       Shell          可选的 task 委派入口
                                ls/read/write/...      execute
```
