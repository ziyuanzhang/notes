# DeepAgents-1-总览 （深度代理 -- 任务执行深度更深）

Deep Agents = LangChain 零部件 + LangGraph 运行时 + 预组装的 Agent Harness，让 Agent 能"长期、复杂、多步骤"地真正干活，而不只是会调工具。

```bash
# ======================= 始终围绕这一条主线： ===================================
Deep Agents 知识体系
│
├── 1. 定位与本质
│   ├── 是什么：LangChain 能力 + LangGraph Runtime 预组装的 Agent Harness
│   ├── 不是什么：不是新 LLM 原理，不是更强模型
│   ├── 核心价值：长期、复杂、多步骤任务的"深执行/深上下文/深委派/深可控"
│   └── 不适用：固定流程（用 LangGraph）、简单问答（用普通 Agent）
│
├── 2. 技术栈层级（自下而上）
│   ├── LangGraph：Durable Runtime（State/Resume/Streaming/HITL/Checkpointer）
│   ├── LangChain：Building Blocks（Model/Tool/Middleware/MCP/Agent 抽象）
│   ├── Deep Agents：Harness（create_deep_agent 组装入口）
│   └── 业务 Agent：agent.ainvoke() 启动
│
├── 3. Runtime 层（Agent 怎么跑）
│   ├── Agent Loop（LLM 决策 ↔ Tool 执行循环，含终止条件）
│   ├── Runtime Context（运行时上下文与依赖，非执行结果）
│   ├── State（运行状态 + Checkpointer 持久化）
│   ├── Middleware（横切能力：Filesystem/Summarization/HITL/Guardrail/Retry/Caching）
│   └── 执行分工：LLM 产生 Tool Call → Runtime/Loop 执行 → Middleware/Backend/Env 提供能力
│
├── 4. 四大核心能力
│   ├── 4.1 Execution Environment（执行环境）
│   │   ├── Tools（Custom / MCP / Built-in[内置工具]）
│   │   ├── virtual Filesystem（虚拟 FS，Agent 外部工作记忆）
│   │   │   └── Backend[后台]（State/Disk/Store/Sandbox/Custom）
│   │   ├── Filesystem Permissions（文件系统权限）
│   │   └── Code Execution（Sandbox[沙盒] 真环境 / Interpreter 轻量解释器）
│   │
│   ├── 4.2 Context Management（上下文管理）
│   │   ├── Summarization（历史压缩）
│   │   ├── Context Offloading（外置到 Filesystem）
│   │   ├── Skills（能力知识包，Progressive Disclosure）
│   │   ├── Memory（长期规则/偏好，AGENTS.md 载体）
│   │   ├── Prompt Caching（缓存）
│   │   └── Context Engineering（决定模型可见信息集合 + 压缩/隔离/引用策略）
│   │
│   ├── 4.3 Delegation（委派）
│   │   ├── Subagents（独立 Context，只回传结果，可并行/专业化/失败隔离）
│   │   └── Task Planning（Todo list，可选非强制）
│   │
│   └── 4.4 Steering（行为引导/控制）
│       └── HITL（approval 批准、interrupts 中断，依赖 LangGraph interrupt + durable execution）
│
├── 5. 关键概念辨析（易混淆组）
│   ├── Thread（会话维度） vs State（运行状态快照）
│   ├── State（运行状态） vs Store（跨 Thread 数据存取）
│   ├── Memory（长期复用策略） vs Context（当前推理视图）
│   ├── Filesystem（文件组织模型） vs StateBackend（文件操作后端实现）
│   ├── Skills（怎么做某类事的方法） vs Memory（长期规则/偏好）
│   └── 一句话：Context 是视图，State/Store/Filesystem 是存储，Memory 是存储上的策略，Thread 是会话维度
│
├── 6. 生态与协议定位
│   ├── LangGraph：Runtime / Workflow Engine（怎么可靠运行）
│   ├── LangChain：Agent Building Blocks（零部件怎么组合）
│   ├── Deep Agents：Agent Harness（复杂能力预组装）
│   ├── MCP：Tool/Context 标准连接协议（Model Context Protocol）
│   ├── A2A：Agent-to-Agent 协作协议
│   ├── AG-UI：Agent-UI 交互协议
│   ├── ACP：Agent Client Protocol
│   └── RAGFlow：RAG/知识库平台（知识解析/索引/检索/召回）
│
└── 7. 学习路线（五阶段）
    ├── 认知：是什么 → Quickstart → 架构/Agent Loop
    ├── 基础：Model → Tools → Runtime（State/Backend/Permissions/FS/Sandbox）
    ├── 上下文：Context Engineering → Middleware
    ├── 高级：Subagents → HITL → Fault Tolerance
    └── 工程化：Multimodal → Evaluation → Production → Frontend/Protocol
```

MCP (Model Context Protocol): 模型上下文协议

## 一、定位与本质

Deep Agents 是一个独立的 deepagents Python 库，建立在 LangChain 的核心构建块之上，并使用 LangGraph 作为 Runtime。

- 🔥 Deep Agents 的重点：不是“让 Agent 会调用工具”，而是让 Agent 能够长期、复杂、多步骤地完成任务。

- Deep Agents 的"不适用场景"
  1. 严格固定流程（如审批流、状态机）: 用 LangGraph 更合适
  2. 简单单轮问答: 普通 LangChain Agent 足够，Deep Agents 是过度设计
  3. 强实时低延迟场景: 多层 Harness 带来额外开销，需评估
  4. 完全确定性输出要求: LLM 驱动的 Agent Loop 本质非确定，需配合 Guardrail/Evaluation

## 二、技术栈层级（自上而下）

```bash
┌────────────────────────────────────────────────────────────────────────────┐
│              你的业务 Agent                                                 │
├────────────────────────────────────────────────────────────────────────────┤
│           Deep Agents（Agent Harness）                                      │
│  ┌──────────┬──────────┬──────────┬────────────────┐                       │
│  │ Execution│ Context  │Delegation│ Steering       │                       │
│  │ Environ. │ Manage.  │ （委派）  │（行为引导/控制）  │                       │
│  └──────────┴──────────┴──────────┴────────────────┘                       │
│  ┌─────────────────────────────────────────────────┐                       │
│  │        Middleware（横切能力层）                   │                       │
│  └─────────────────────────────────────────────────┘                       │
├────────────────────────────────────────────────────────────────────────────┤
│      LangChain（Model/Tool/Middleware/MCP）                                 │
├────────────────────────────────────────────────────────────────────────────┤
│   LangGraph（Runtime / State / Durable / Streaming / HITL / Checkpointer）  │
└────────────────────────────────────────────────────────────────────────────┘
```

- LangGraph = 怎么可靠地运行 Agent
- LangChain = Agent 的各种零部件
- Deep Agents = 把复杂 Agent 常用能力组装好的“高级 Agent Harness”

- Middleware 是 Deep Agents Harness 的"横切能力层"，典型内置 Middleware 包括：
  - Filesystem Middleware（把文件工具注入 Agent）
  - Summarization Middleware（历史压缩）
  - Human-in-the-loop Middleware（中断/审批）
  - Guardrail / Retry Middleware（容错）
  - Prompt Caching Middleware（缓存）

  Middleware 的本质是**在 Agent Loop 的模型调用前后、工具调用前后插入可组合的拦截逻辑**，这是 Deep Agents 能"预组装"大量能力的关键机制。

## 三、Runtime层 (Agent 怎么跑)

- 包括：
  - Agent Loop
  - State
  - Context
  - Middleware
  - Tool execution
  - 模型调用
  - 暂停/恢复

```bash
# create_deep_agent() 是组装入口，不是运行时本身。
# Deep Agent Harness 是在运行时围绕 LLM 建起来的一套“Agent 工作能力/机制”。

              create_deep_agent(Model, Prompt, Tools, Middleware, Subagents, Backend, Memory,....)
                              │
                              ▼
                       Deep Agent / Harness
                              │
                              ▼
                       agent.ainvoke()
                              │
                              ▼
                    ┌─────────────────┐
                    │  Agent Runtime  │
                    └────────┬────────┘
                             │
                             ▼
                       ┌───────────┐
                       │ Agent Loop│
                       └─────┬─────┘
                             │
                             ▼
                            LLM
                             │
                    ┌────────┴────────┐
                    │                 │
                    ▼                 ▼
                 Answer           Tool Call
                    │                 │
                    ▼                 ▼
                   END              Runtime
                                      │
                                      ▼
                                  Execute Tool
                                      │
                                      ▼
                                  Tool Result
                                      │
                                      ▼
                                    State
                                      │
                                      ▼
                                     LLM
                                      │
                                      └─────── Loop
                # 终止条件：
                  # 1. LLM 返回最终答案（无 tool call）
                  # 2. 达到最大迭代步数（max iterations）
                  # 3. 触发 HITL 中断等待人工
                  # 4. 遇到不可恢复错误 / 被 Middleware 拦截终止

    # agent.ainvoke() 开启 Agent Runtime，然后 Runtime 驱动 Agent Loop。
                                  │
                                  ▼
                           Agent Runtime
                                  │
                                  ▼
                            Agent Loop
                                  │
                     ┌────────────┴────────────┐
                     ▼                         ▼
                  LLM决策                   Tool执行
                     │                         │
                     └───────────循环──────────┘

    # -------------------------------------------------------
                         │
                         ▼
                 Runtime Context
                         │
                  当前运行时的
                 上下文 / 依赖
     # Runtime Context 是运行时提供/携带的上下文和依赖，不是 Harness 执行完之后产生的结果。

     # ----------------------------------------------------------------------
     # LLM 负责产生 Tool Call → Agent Runtime/Agent Loop 负责真正执行 Tool → Middleware/Backend/Execution Environment 提供执行能力。
         create_deep_agent()
                 ↓
         Deep Agent Harness
                 ↓
         Agent Runtime
                 ↓
         Agent Loop
                 ↓
         ┌─────────┬────────────┬──────────────┐
         │ Model   │ Middleware │ Tool/Subagent│
         └─────────┴────────────┴──────────────┘
                             ↓
                   Execution Environment
                             ↓
                       Filesystem(虚拟文件系统)
                             ↓
                 Filesystem Middleware
                             ↓
                    Filesystem Tools
                             ↓
                          Backend
```

## 四、Deep Agents 的四大核心能力

### 4.1、 Execution environment (执行环境)

#### 4.1.1、 Execution Environment：Agent 真正“干活”

- 普通 Agent： LLM --> 调用几个 API
- Deep Agents：

  ```bash
                    Agent
                      │
          ┌───────────┼────────────┐
          ↓           ↓            ↓
        Tools      Filesystem     Code
                  （虚拟文件系统）
          │           │            │
       API/DB       read/write    execute
  ```

- 也就是说 Agent 可以：
  - 调 API
  - 查数据库
  - 读文件
  - 写文件
  - 修改文件
  - 搜索文件
  - 执行代码
  - 执行 shell
  - 使用 MCP

    这就已经很接近：Coding Agent / Research Agent（研究型 Agent）/ Data Agent ,而不仅仅是聊天机器人。

#### 4.1.2、 Virtual Filesystem：这是 Deep Agents 很关键的设计

virtual Filesystem (虚拟文件系统): Agent 不需要把所有东西都塞进：LLM Context，而可以：

```bash
        LLM Context
             │
   当前真正需要的信息
             │
             ▼
     ┌──────────────┐
     │ Virtual FS   │
     ├──────────────┤
     │ research.md  │
     │ result.json  │
     │ code.py      │
     │ report.md    │
     └──────────────┘
```

这就是：Context Offloading（上下文卸载）

- 文件系统实际上成为 Agent 的“外部工作记忆”。

#### 4.1.3、 MCP：Deep Agents 和你之前学的 MCP 完全可以接起来

#### 4.1.4、 Code Execution

Deep Agents 支持两种：

- Sandbox = 真正操作环境: execute --> shell --> Python / CLI / tests / dependencies
- Interpreter = 轻量计算环境(非完整 Shell): 例：eval --> JavaScript/Python

### 4.2、Context Management（上下文管理）

```bash
                         Agent
                           │
                           ▼
                  Context Management
                           │
              ┌────────────┴────────────┐
              │                         │
              ▼                         ▼
        Summarization              Context Offloading(上下文卸载)
              │                         │
              ▼                         ▼
       压缩历史信息                 外置大量内容
              │                         │
              │                         ▼
              │                    Filesystem
              │                         │
              │                    ┌────┴────┐
              │                    ▼         ▼
              │                 write      read
              │
              └────────────┬──────────────┘
                           ▼
                    Relevant Context
                           │
                           ▼
                          LLM
```

- Agent 的“工作空间”怎么实现？

Filesystem(虚拟文件系统) Tools --> Backend --> State / Disk / Store / Hub / Sandbox / Custom Storage

| Backend 类型   | 存储位置           | 适用场景               |
| -------------- | ------------------ | ---------------------- |
| StateBackend   | LangGraph State 内 | 轻量、随会话状态持久化 |
| DiskBackend    | 本地磁盘           | 本地开发、真实文件操作 |
| StoreBackend   | LangGraph Stor     | e 跨 Thread 共享文件   |
| SandboxBackend | 沙盒环境           | 隔离执行、安全敏感场景 |
| Custom Backend | 自定义             | 对接对象存储/云盘等    |

#### 4.2.1. Skills：不要把所有知识塞进 System Prompt

```bash
    skills/
    ├── python/
    │   └── SKILL.md
    ├── react-native/
    │   └── SKILL.md
    ├── fastapi/
    │   └── SKILL.md
    ├── postgresql/
    │   └── SKILL.md
    └── security/
        └── SKILL.md
```

- Agent 启动时：只读取 Skill 的基本信息
- 真正需要时： 需要 FastAPI --> 加载 fastapi/SKILL.md

这叫：Progressive Disclosure（渐进式披露）

#### 4.2.2. Memory：长期记忆

Deep Agents 使用： AGENTS.md 作为一种 Memory 载体。

例如：

```bash
    project/
    ├── AGENTS.md
    ├── src/
    ├── tests/
    └── docs/
```

Agent 每次进入项目，都可以知道：

- 这个项目：
  - 使用什么技术栈
  - 编码规范
  - 项目约定
  - 架构规则

所以它不是：Conversation Memory 这么简单。

而更像：项目级 Agent Instructions / Long-term Context

#### Skills 和 Memory 不一样

- Skill = 能力/方法
  1. 我应该怎么做某类事情(步骤)？

- Memory = 长期规则/偏好/上下文
  1. 这个项目/这个用户长期有什么规则（规则）？

#### 4.2.3. Context Management：Deep Agents 真正的“深”在哪里

```bash
Input Context: System Prompt + Memory + Skills + Tools
      ↓
Compression(压缩): 历史信息 → Summarization → 压缩 → 保留重要信息
      ↓
Isolation(隔离): 这是 Subagent(子代理) 的核心, 每个 Subagent(子代理)：自己的 Context, 而不是全部污染 Main Agent。
      ↓
Long-term Memory
```

| 维度     | 含义                                       | 对应机制                                                            |
| -------- | ------------------------------------------ | ------------------------------------------------------------------- |
| 深执行   | 能读写文件、执行代码、操作环境，不止调 API | (虚拟文件系统) + Code Execution + Sandbox                           |
| 深上下文 | 上下文可压缩、可卸载、可隔离、可长期记忆   | Summarization + Context Offloading(上下文卸载) + Subagents + Memory |
| 深委派   | 任务可拆解、可并行、可递归委派             | Subagents + Task Planning                                           |
| 深可控   | 关键动作可人工审批、可中断恢复             | HITL + LangGraph Durable Execution                                  |

#### 4.2.4. Context Engineering：决定模型当前推理时可见的全部信息集合（System Prompt / Memory / Skills / Tools / 消息历史 / 文件引用 / 媒体），以及这些信息如何被压缩、隔离、卸载和引用。

### 4.3、Delegation：委派

#### 2.3.1. Subagent(子代理)：这是 Deep Agents 的另一大特色

每个 Subagent(子代理) 有自己的 Context。 而且它只把最终结果返回给 Main Agent。

#### 2.3.2. Task Planning：Todo(待办事项 / 任务清单) -- 【可选】

Planning 并不是 Deep Agents 的核心强制能力。

### 4.4、Steering：行为引导/控制

#### 4.4.1. Human-in-the-loop

底层依赖：LangGraph interrupt / durable execution

## 五、Thread 🆚 Memory 🆚 Context 🆚 State 🆚 Store 🆚 Filesystem（虚拟文件系统） 🆚 StateBackend

- Thread: 一次会话的生命周期(会话线程);
- State: Thread 内每次运行的快照（由 Checkpointer 持久化）;
- Store: 跨 Thread 的长期数据（Memory 的底层载体）;

- Memory: Store 之上封装的"长期记忆能力"（读写策略 + AGENTS.md 等载体）
- Filesystem(虚拟文件系统): Agent 的工作空间抽象（可由 StateBackend / DiskBackend 等实现）;
- Context: 每次 LLM 调用时实际拼装出的信息集合（是"视图"，不是"存储"）

一句话：Context 是"视图"，State/Store/ Filesystem(虚拟文件系统) 是"存储"，Memory 是"存储之上的策略"，Thread 是"会话维度"。

```bash
                       Deep Agent
                            │
                     ┌──────┴──────┐
                     ▼             ▼
                  Thread        Context
                 （会话）       （模型上下文）
                     │             │
                     ▼             ▼
                   State       System Prompt
                 （运行状态）   Messages / Files
                     │             │
                     ▼             ▼
                Checkpointer    Context Engineering
                 （状态持久化）  （上下文工程）
# -----------------------------------------------------------------------------
                持久化与文件访问体系
                            │
              ┌─────────────┴─────────────┐
              ▼                           ▼
           Memory                       Filesystem
          （长期记忆）                    （虚拟文件系统）
              │                           │
              ▼                           ▼
           Store                    StateBackend
       （跨 Thread 数据）            （文件操作接口）
              │                           │
              ▼                           ▼
       Store 实现/存储               实际文件数据
# -------------------------------------------------------------------------
Thread
  │
  ▼
State
  │  保存当前消息、任务进度和状态数据
  ▼
StateBackend
  │  提供 read_file / write_file 等操作
  ▼
虚拟文件空间
  │
  ▼
Agent 读取项目文件并生成分析结果
  │
  ├── 相关文件内容 ──→ Context ──→ 模型推理
  │
  └── 有价值的经验 ──→ Memory ──→ Store
                                      │
                                      ▼
                              后续 Thread 可复用
```

| 概念                     | 本质                   | 核心问题                 |
| ------------------------ | ---------------------- | ------------------------ |
| Thread                   | 会话标识与会话维度     | 哪一条对话？             |
| State                    | 运行状态数据           | 当前执行状态是什么？     |
| Memory                   | 长期记忆能力与内容     | 以后值得记住什么？       |
| Context                  | 当前推理的信息集合     | 模型现在能看到什么？     |
| Store                    | 跨 Thread 数据存取机制 | 长期数据如何保存和查找？ |
| Filesystem(虚拟文件系统) | 文件组织与访问模型     | 文件如何按路径组织？     |
| StateBackend             | 文件操作的具体后端实现 | 文件读写实际怎么执行？   |

- 最容易混淆的三组关系：
  - State ≠ Store：一个管理运行状态，一个提供跨 Thread 的数据存取。
  - Memory ≠ Context：一个面向长期复用，一个面向当前推理。
  - Filesystem(虚拟文件系统) ≠ StateBackend：一个是文件组织与访问模型，一个是实现文件操作的后端。

## 六、生态、协议、定位

### Deep Agents 🆚 普通 LangChain Agent

| 能力                           | 普通 LangChain Agent | Deep Agents                    |
| ------------------------------ | -------------------- | ------------------------------ |
| LLM                            | ✅                   | ✅                             |
| Tool Calling                   | ✅                   | ✅                             |
| MCP                            | ✅                   | ✅                             |
| Agent Loop                     | ✅                   | ✅                             |
| LangGraph Runtime              | 可使用               | 内置                           |
| Filesystem(虚拟文件系统)       | 自己做               | **内置**                       |
| Memory                         | 自己设计             | **内置机制**                   |
| Skills                         | 自己设计             | **内置**                       |
| Context Offloading(上下文卸载) | 自己做               | **内置**                       |
| Summarization                  | 自己做               | **内置**                       |
| Subagent(子代理)               | 自己设计             | **内置（task tool 委派机制）** |
| HITL                           | 自己设计/组合        | **内置支持**                   |
| Permissions                    | 自己做               | **内置**                       |
| Planning                       | Middleware           | 可选                           |
| Code Execution                 | 自己接               | 支持                           |

Deep Agents 不是“更强的 LLM”，而是“更多 Agent 基础设施已经替你组装好了”。

### 3.1 Deep Agents 🆚 LangChain

- LangChain = 零部件 / Framework
  1. LangChain ≈ Spring 的零部件生态（Spring Boot Starters / Spring Data / Spring Security 等模块化组件） 提供大量基础能力

- Deep Agents = 用这些零部件组装好的高级 Agent Harness
  1. Deep Agents ≈ 基于这些能力提供一套更完整的 Agent 应用骨架

### 3.2 Deep Agents 🆚 LangGraph

- LangGraph: 固定流程; 流程可控、节点明确、状态明确。
- Deep Agents: 如果你的需求是：“去完成这个任务”, 而不是：“严格按照这个流程执行” 那么 Deep Agents 更合适。

1. LangGraph: 我告诉 Agent 怎么走;
2. Deep Agents: 我给 Agent 一个复杂任务，Agent 自己决定怎么完成;

### 定位

- LangGraph: Runtime / Workflow Engine

  解决：Agent 怎么可靠运行？

- LangChain: Agent Building Blocks

  解决：Model / Tool / Middleware / MCP 怎么组合？

- Deep Agents: Agent Harness

  解决：
  - 复杂 Agent 需要的文件系统、
  - Memory、Skills、Subagent(子代理)、
  - Context 管理、HITL 等能力，
  - 不想自己一个个搭怎么办？

| 名称    | 定位                      | 解决什么问题                   |
| ------- | ------------------------- | ------------------------------ |
| MCP     | 工具/上下文连接协议 Agent | 如何标准化连接外部工具与数据   |
| A2A     | Agent-to-Agent 协议       | 多个 Agent 之间如何协作通信    |
| AG-UI   | Agent-UI 协议             | Agent 如何与前端界面交互       |
| ACP     | Agent Client Protocol     | 客户端与 Agent 的通信协议      |
| RAGFlow | RAG/知识库平台            | 企业知识解析、索引、检索、召回 |

## 七、总结

### 三层技术栈

| 层          | 角色                                      | 回答的问题                                                                  |
| ----------- | ----------------------------------------- | --------------------------------------------------------------------------- |
| LangGraph   | Runtime / Workflow Engine                 | Agent 怎么可靠运行？（State/Resume/Streaming/HITL）                         |
| LangChain   | Building Blocks Model/Tool/Middleware/MCP | 怎么组合？                                                                  |
| Deep Agents | Agent Harness                             | 复杂 Agent 的文件系统/Memory/Skills/Subagent/Context 管理不想自己搭怎么办？ |

### 四大核心能力

1. Execution Environment：Tools + 虚拟 Filesystem + Permissions + Code Execution（Sandbox/Interpreter）→ Agent 真正"干活"

2. Context Management：Summarization + Offloading + Skills（渐进披露）+ Memory（AGENTS.md）+ Caching → Agent "记得住、看得清"

3. Delegation：Subagents（独立 Context、结果回传、可并行）+ 可选 Task Planning → Agent "会拆活、会委派"

4. Steering：HITL（approval/interrupt，基于 LangGraph durable execution）→ Agent "关键动作可人工把关"

### 关键辨析（最易混淆）

- State ≠ Store：运行状态 vs 跨 Thread 数据存取
- Memory ≠ Context：长期复用策略 vs 当前推理视图
- Filesystem ≠ StateBackend：文件组织模型 vs 文件操作后端实现
- Skills ≠ Memory：方法（怎么做）vs 规则（长期偏好）
- Context 是视图，不是存储

### 与普通 LangChain Agent 的本质差异

普通 Agent 给你"能调工具的 LLM"；Deep Agents 给你"文件系统、长期记忆、技能按需加载、上下文压缩卸载、子代理委派、人工审批、权限控制**全部预组装好**的复杂任务执行框架"。

### 适用边界

- ✅ 适合：长期、复杂、多步骤、需要文件/代码/多 Agent 协作/人工把关的任务（Coding Agent、Research Agent、Data Agent）
- ❌ 不适合：固定流程（用 LangGraph）、简单单轮问答（用普通 Agent）、强确定性输出（需 Guardrail + Evaluation）

### 学习主线（始终围绕）

```text
Deep Agent → agent.ainvoke() → Runtime → State/Context/Middleware
→ Filesystem/Tools → LLM → Answer 或 Tool Call → Runtime 执行
→ Tool/Subagent → State → LLM → Loop（直到终止）
```

## 八、学习路线

Runtime 是 Agent 执行过程中承载状态、配置、上下文、工具执行、后端访问等运行时信息/能力的概念

```bash
├── 一、认知(1-3)
│      ├── 1. Deep Agents 是什么
│      │       ↓
│      ├── 2. Quickstart
│      │       ↓
│      └── 3. 核心架构 / Agent Loop
│
├── 二、基础能力(4-6)
│      ├── 4. Model
│      │       ↓
│      ├── 5. Tools
│      │       ↓
│      └── 6. Runtime
│             ├── State
│             ├── Backend
│             ├── Permissions
│             ├── Filesystem(虚拟文件系统)
│             └── Sandbox
│
├── 三、上下文（7、8）
│      ├── 7. Context Engineering
│      │      ├── Context Management
│      │      ├── Skills
│      │      ├── Memory
│      │      └── Retrieval
│      │        ↓
│      └── 8. Middleware
│             ├── Overview
│             ├── Built-in Middleware
│             └── Custom Middleware
│
├── 四、高级能力（9-11）
│      ├── 9. Subagents
│      │      ├── Delegation
│      │      ├── Subagents
│      │      ├── Dynamic Subagents
│      │      └── Async Subagents
│      │        ↓
│      ├── 10. Steering
│      │      └── HITL(Human-in-the-loop)
│      │        ↓
│      └── 11. Fault Tolerance
│
└── 五、工程化(12-15)
       ├── 12. Multimodal
       │       ├── Interpreter
       │       ├── Event Stream
       │       └── Streaming
       │        ↓
       ├── 13. Evaluation
       │        ↓
       ├── 14. Production
       │        ↓
       └──15. Frontend / Protocol
              ├── Frontend
              ├── Modes
              ├── ACP
              ├── MCP + LangChain
              ├── A2A
              └── AG-UI


```
