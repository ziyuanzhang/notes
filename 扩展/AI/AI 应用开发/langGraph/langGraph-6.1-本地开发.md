# langGraph-6.1-本地开发

Graph 构建完成后，如何把它变成一个可以通过 HTTP API 访问、由外部应用调用的服务？

LangGraph 不只是一个 Python 图执行库，它还提供了一套 Agent Server 运行体系，可以把 Graph 包装成标准化的 API 服务。

## 概念理解

<img src="./img/langGraph-6.1-应用运行体系.png" alt="应用运行体系" width=800 />

- Graph API: 定义 Agent 逻辑
- LangGraph Application: 组织可运行的应用
- Agent Server: 将 Graph 变成服务
- Studio: 可视化调试和交互

❗Studio 不是 Agent Server，也不是 Graph 的执行引擎。

## 二、为什么需要 Agent Server？

它的价值不是让 Graph 能执行，而是让 Graph 能以服务的形式运行。

## 三、层级关系：Graph、Application、Server、Studio

| 层级           | 组成                           | 主要职责              |
| -------------- | ------------------------------ | --------------------- |
| 业务逻辑层     | StateGraph、Node、Edge         | Agent 工作流          |
| 应用组织层     | langgraph.json、依赖、入口模块 | 定义应用              |
| 服务运行层     | Agent Server                   | 加载、调度、执行、API |
| 调试交互层     | LangGraph Studio               | 可视化调试            |
| 部署基础设施层 | DB、Redis、对象存储等          | 持久化与运行支撑      |

Agent Server 并不等于 LangGraph Cloud。

Agent Server 可以在自己的机器或服务器上运行，而 LangSmith 是另一层平台服务。

## 四、工作原理：执行 langgraph dev 后发生了什么？

### 4.1 启动过程

```bash
开发者
  │
  │ langgraph dev
  ▼
LangGraph CLI
  │
  ├── 读取 langgraph.json
  │
  ├── 加载 Python 依赖
  │
  ├── 导入 Graph
  │
  ├── 编译 / 准备 Graph
  │
  ▼
Agent Server
  │
  ├── 暴露 HTTP API
  ├── 管理 Assistant  # Graph的一个可配置运行实例
  ├── 管理 Thread # 一段对话或执行上下文
  ├── 管理 Run # 一次具体执行任务
  ├── 提供 Stream # 实时向客户端推送执行事件
  ├── Checkpoint # Graph 执行过程中的状态快照
  ├── /store
  ├── /docs
  ├── ... 等
  │
  ▼
127.0.0.1:2024

```

| 地址                       | 作用             |
| -------------------------- | ---------------- |
| http://127.0.0.1:2024      | Agent Server API |
| http://127.0.0.1:2024/docs | API 文档         |

- 尤其是 Assistant 和 Thread：
  - Graph 是执行逻辑的蓝图。
  - Assistant 是基于 Graph 创建的运行配置实例。
  - Thread 是一次持续交互所使用的会话上下文。
  - Run 是一次执行。

- 例如：

  ```text
  Graph: customer_service

  Assistant A: 客服机器人（GPT-4.1）
  Assistant B: 客服机器人（本地模型）

  Thread 001
    ├── Run 001：用户询问订单
    ├── Run 002：用户继续追问
    └── Run 003：用户要求退款

  Thread 002
    └── Run 001：另一个用户咨询
  ```

  因此，不要把 Assistant、Thread、Run 理解成三个不同的 Graph。

### 4.2 为什么需要统一的 Agent Server API？

- Agent Server 提供了更加完整的 API 体系：
  - Assistant 管理
  - Thread 创建与查询
  - Run 创建与执行
  - Stream 流式输出
  - 中断和恢复
  - 状态查询
  - 历史记录管理

这也是后面 Python SDK 和 REST API 能够直接调用服务的原因。

### 4.3 langgraph dev 和 langgraph up 的区别

文档里的 langgraph dev 不是完整的生产部署方案。

| 对比     | langgraph dev    | langgraph up         |
| -------- | ---------------- | -------------------- |
| 定位     | 本地开发         | Docker 本地运行      |
| Docker   | 不需要           | 需要                 |
| 热重载   | 支持             | 取决于配置           |
| 运行环境 | 轻量开发服务器   | 容器化 Agent Server  |
| 持久化   | 开发环境本地存储 | 可使用持久化服务     |
| 生产用途 | 不推荐           | 需要进一步配置和授权 |

## 五、代码解读：逐步拆解文档中的 7 个步骤

### 5.1 安装 LangGraph CLI

#### 5.1.1 `pip install -U "langgraph-cli[inmem]"`

这里不是安装 LangGraph Graph API 本身。

- 而是安装：
  - `langgraph-cli`：命令行工具。
  - `[inmem]`：开发模式所需的额外依赖。

- 可以把它理解成：

  ```text
    langgraph
        └── 定义和执行 Graph

    langgraph-cli
        └── 创建项目、启动 Agent Server
  ```

#### 5.1.2 `uv add "langgraph-cli[inmem]"`

如果是独立 CLI 工具，也可以使用 uv tool 管理，但需要注意项目运行环境中的依赖仍然要正确安装。

### 5.2 创建 LangGraph 项目

`langgraph new path/to/your/app --template new-langgraph-project-python`
生成项目骨架

```text
my-agent/
│
├── src/
│   └── agent/
│       ├── __init__.py
│       └── graph.py
│
├── pyproject.toml
├── langgraph.json
├── .env.example
└── README.md
```

其中最重要的是：langgraph.json,

- 它负责告诉 Agent Server：
  - 应用依赖在哪里。
  - Graph 的入口在哪里。
  - 需要加载哪些环境变量。
  - 如何找到要运行的 Agent。

- langgraph.json

  ```text
  {
    "dependencies": ["."],
    "graphs": {
      "agent": "./src/agent/graph.py:graph"
    },
    "env": ".env"
  }
  ```

  agent(冒号前的) 就是后面 SDK 调用时使用的 Assistant 标识符

- 说明

  ```text
    client.runs.stream(
        None,
        "agent",
        input={...}
    )
  ```

  "agent" 并不是 Python 文件名，也不是 Graph 类名，而是 langgraph.json 中定义的 Graph ID。

### 5.3 安装项目依赖

```bash
cd path/to/your/app

# --  (可编辑安装) 会让 Python 环境关联到当前源码目录 -------
# 修改：src/agent/graph.py 不需要每次重新安装项目。
pip install -e .  #`-e` 表示 Editable Mode

# -- (普通安装) 会将项目安装到 Python 环境中 -------
pip install . #

# -- 如果项目使用 uv：要确保项目依赖已经在 pyproject.toml 中声明。
uv sync
```

### 5.4 创建 .env

```text
LANGSMITH_API_KEY=lsv2...

LANGSMITH_AGENT_ID="<your-agent-id>"

LANGSMITH_AGENT_ENVIRONMENT="local"
```

| 配置                        | 用途                |
| --------------------------- | ------------------- |
| LANGSMITH_API_KEY           | LangSmith 身份认证  |
| LANGSMITH_AGENT_ID          | 指定关联的 Agent    |
| LANGSMITH_AGENT_ENVIRONMENT | 指定 Agent 所属环境 |

它们涉及 LangSmith 的 Agent 标识和环境管理，不是你编写 StateGraph 必须使用的变量。

- Agent Server 本身和 LangSmith 平台不是同一个东西。
  1. 本地 API 服务、Graph 运行逻辑、业务代码可以放在你自己的机器上；LangSmith API Key 则意味着你引入了外部平台的身份认证或集成能力。

  2. Agent ID / Environment 配置是面向 Agent addressing 的场景，不应该机械地认为所有本地 LangGraph 项目都必须配置它们。

  3. Agent addressing（Agent 寻址/寻址引用） 指的是：调用 Agent 平台 API 时不内联整份配置，而是用 Agent ID + Environment ID（或环境模板 ID）这类标识符去"定位"一个已经创建好的 Agent 定义和运行环境，让平台按 ID 把它解析出来加载。

### 5.5 启动 Agent Server

`langgraph dev`

- 默认地址：

  | 地址                       | 作用             |
  | -------------------------- | ---------------- |
  | http://127.0.0.1:2024      | Agent Server API |
  | http://127.0.0.1:2024/docs | API 文档         |
  | Studio URL 可视化调试界面  |

### 5.6 使用 Studio 测试 Agent

Studio 是一个专门面向 LangGraph 的可视化开发工具。

- 它可以帮助你：
  1. 查看 Graph 节点和边。
  2. 查看执行路径。
  3. 输入测试数据。
  4. 查看 State 变化。
  5. 调试执行过程。
  6. 查看中断和恢复过程。

langgraph dev 运行在本地，而文档提供的 Studio URL 是：
`https://smith.langchain.com/studio/?baseUrl=http://127.0.0.1:2024`

- 这意味着：
  - Graph 运行在本地。
  - Studio UI 运行在 LangChain 托管的网站。
  - Studio 通过 baseUrl 连接本地 Agent Server。

它不是完全离线的开发方案。如果要求完全自主可控，就不能把 LangSmith Studio 当作必要组件。

### 5.7 使用 Python SDK 调用 Agent

`pip install langgraph-sdk`

```python
from langgraph_sdk import get_client
import asyncio

client = get_client(url="http://localhost:2024")  # 第一部分: 创建客户端

async def main():
    async for chunk in client.runs.stream( # 第二部分: 调用 Run
        None, # 2.1 Thread ID
        "agent", # 2.2 	标识符 Assistant / Graph ID，agent(langgraph.json中 冒号前的)
        input={ # 2.3 输入数据
            "messages": [
                {
                    "role": "human",
                    "content": "What is LangGraph?"
                }
            ]
        }
    ):
        print(chunk.event)
        print(chunk.data)

asyncio.run(main())

# 第一部分: 创建客户端;
# 第二部分: 调用 Run: client.runs.stream(;
# 第三部分：流式读取 async for chunk in ...;
# 为什么不是：result = await client.runs.create(...) 因为 stream() 返回的是事件流。
```

这里的 None 表示 Threadless Run，不使用持久化 Thread 的无会话执行方式。
如果要进行多轮对话，通常应该先创建 Thread，然后将 Thread ID 传入 Run。

## 六、能力边界：Agent Server 能做什么，不能做什么？

| 能力           | Graph API                    | Agent Server     |
| -------------- | ---------------------------- | ---------------- |
| 定义节点和边   | 负责                         | 不负责           |
| State 管理     | 负责                         | 提供运行管理接口 |
| 条件路由       | 负责                         | 不负责           |
| Send / Command | 负责                         | 不负责           |
| Graph 执行     | 提供执行引擎                 | 负责服务化调度   |
| HTTP API       | 不提供完整服务 API           | 负责             |
| Thread 管理    | 通过 Checkpointer 等机制实现 | 提供统一管理 API |
| Run 管理       | 不负责服务级管理             | 负责             |
| 并发服务运行   | 需要自行集成                 | 提供运行机制     |
| 持久化         | 提供相关接口                 | 集成持久化后端   |

- langgraph dev 主要用于开发和测试。

- 生产环境还需要考虑：
  - PostgreSQL：Assistant、Thread、Run 等资源及持久化状态。
  - Redis：任务队列相关的信号、取消和流式消息通信。
  - Agent Server：正式运行环境。
  - Docker：容器化构建和部署。
  - 反向代理、认证授权、监控、日志等外围设施。

- 官方 Agent Server 的运行架构中，
  - PostgreSQL： 负责持久化
  - Redis ：负责任务协调和实时通信。

- 有一点需要强调：
  - Redis 并不是用来保存 Agent 长期记忆的数据库。
  - 长期记忆通常由 Store 负责，短期执行状态则通过 Checkpointer 保存。

## 七、对比：三种运行方式有什么区别？

| 维度           | 直接调用 Graph | Agent Server | LangSmith Cloud |
| -------------- | -------------- | ------------ | --------------- |
| Graph 执行     | 自己集成       | 官方运行体系 | 官方运行体系    |
| HTTP API       | 自己开发       | 内置         | 内置            |
| Thread / Run   | 自己管理       | 内置         | 内置            |
| 基础设施       | 自己决定       | 自己配置     | 平台托管        |
| LangSmith 依赖 | 无             | 视集成方式   | 强              |
| 自主可控性     | 高             | 较高         | 相对较低        |
| 运维工作量     | 较高           | 中等         | 较低            |

### 7.1 FastAPI 直接调用 LangGraph

<img src='./img/langGraph-6.1-模式1自己掌控运行体系.png' alt='模式1自己掌控运行体系'  width=800 />

🔥 LangGraph 是一个 Python 库，直接运行在 FastAPI 所在的 Python 进程中。

- demo

  ```python
  from fastapi import FastAPI
  from langgraph.graph import StateGraph

  app = FastAPI()

  # graph 已经编译完成
  @app.post("/chat")
  async def chat(request: ChatRequest):

      result = await graph.ainvoke(
          request.input,
          config={
              "configurable": {
                  "thread_id": request.thread_id
              }
          }
      )
      return result
  ```

- 执行关系：

  ```text
  前端
    │
    ▼
  FastAPI
    │
    ├── 身份认证
    ├── 权限校验
    ├── 获取用户 Thread
    ├── 检查业务权限
    │
    ▼
  graph.ainvoke()
    │
    ▼
  LangGraph 执行
    │
    ├── Node
    ├── Edge
    ├── Tool
    ├── LLM
    │
    ▼
  PostgreSQL Checkpointer
    │
    ▼
  返回结果
  ```

- 你需要自己开发：

  | 功能           | 是否需要自己实现   |
  | -------------- | ------------------ |
  | Graph 执行     | LangGraph 提供     |
  | Checkpointer   | LangGraph 提供实现 |
  | Store          | LangGraph 提供实现 |
  | Thread CRUD 自 | 己实现业务 API     |
  | Run CRUD       | 自己实现业务 API   |
  | Run 状态管理   | 自己设计           |
  | SSE 流式接口   | 自己实现           |
  | 任务取消       | 自己处理           |
  | 用户权限       | 自己实现           |
  | 多租户隔离     | 自己实现           |

  ❗ 这里的 Thread / Run 是你自己设计的业务 API，不意味着必须从零实现 LangGraph 的 Checkpoint 和执行机制。

- 例如，你可以自己定义：

  ```text
  POST   /api/agents/chat
  POST   /api/threads
  GET    /api/threads
  GET    /api/threads/{id}/messages
  GET    /api/runs/{id}
  POST   /api/runs/{id}/cancel
  ```

  你决定接口格式、数据库表结构、权限体系以及业务规则。

### 7.2 FastAPI 调用 LangGraph Agent Server

<img src="./img/langGraph-6.1-模式2官方提供运行管理体系.png" alt='模式2官方提供运行管理体系' width=800  />

🔥 LangGraph 不再是直接导入 FastAPI 的 Python 库，而是运行在独立的 Agent Server 进程中。FastAPI 通过 HTTP 或 SDK 调用它。

- demo

  ```python
  from fastapi import FastAPI
  from langgraph_sdk import get_client

  app = FastAPI()

  client = get_client(
      url="http://localhost:2024"
  )

  @app.post("/chat")
  async def chat(request: ChatRequest):

      result = await client.runs.create(
          thread_id=request.thread_id,
          assistant_id="agent",
          input=request.input
      )

      return result
  ```

- 执行关系

  ```text
    前端
      │
      ▼
    FastAPI
      │
      ├── JWT
      ├── RBAC
      ├── 多租户
      ├── 业务校验
      │
      ▼ HTTP
      │
    LangGraph Agent Server
      │
      ├── Assistant 管理
      ├── Thread 管理
      ├── Run 管理
      ├── Stream 管理
      │
      ▼
    LangGraph 执行
      │
      ▼
    PostgreSQL + Redis
  ```

### 7.3 模式一：直接调用 Graph 🆚 模式二：Agent Server

| 对比维度     | 模式一：直接调用 Graph | 模式二：Agent Server |
| ------------ | ---------------------- | -------------------- |
| Graph 执行   | LangGraph              | LangGraph            |
| 执行进程     | FastAPI 进程           | 独立 Server 进程     |
| 调用方式     | Python 函数            | HTTP / SDK           |
| Thread 管理  | 自己开发业务层         | 官方提供 API         |
| Run 管理     | 自己开发业务层         | 官方提供 API         |
| 流式输出     | 自己封装               | 官方提供 API         |
| 任务调度     | 自己设计               | 官方运行体系         |
| Checkpointer | 自己配置               | Server 集成          |
| Store        | 自己配置               | Server 集成          |
| 业务认证     | 自己实现               | 自己实现             |
| RBAC         | 自己实现               | 自己实现             |
| 多租户       | 自己实现               | 自己实现             |

❗Agent Server 帮忙管理 Thread，不代表它自动理解用户权限。

### 7.4 PostgreSQL Checkpointer、PostgreSQL Store、Redis 有什么区别？

#### 7.4.1. Checkpointer：检查点管理器，保存执行状态【持久性、短期记忆基础】

```text
Thread 001
   │
   ├── Checkpoint 001
   │      State: 正在查询订单
   │
   ├── Checkpoint 002
   │      State: 查询结果已返回
   │
   └── Checkpoint 003
          State: 等待人工审批
```

- 主要解决：
  - 对话状态保存。
  - Graph 中断后恢复。
  - Human-in-the-loop。
  - 执行历史和状态回溯。

#### 7.4.2. Store：储存，保存长期记忆【持久性、长期记忆基础】

```text
User 001
   │
   ├── 用户偏好
   ├── 历史业务信息
   ├── 长期记忆
   └── 用户相关知识
```

| 对比     | Checkpointer      | Store          |
| -------- | ----------------- | -------------- |
| 主要作用 | 保存执行状态      | 保存长期数据   |
| 作用范围 | Thread / 执行过程 | 跨 Thread      |
| 典型用途 | 中断恢复          | 长期记忆       |
| 生命周期 | 随执行状态管理    | 由业务策略管理 |

#### 7.4.3 Redis：运行时协调与通信

在 Agent Server 的生产运行体系中，Redis 主要用于任务协调、消息通信等运行时功能。

```text
Agent Server
    │
    ├── Run 001
    ├── Run 002
    └── Run 003
         │
         ▼
       Redis
         │
         ├── 任务协调
         ├── 通信
         └── 流式事件传递
```

Redis 不等于 Checkpointer，也不等于 Store。

1. PostgreSQL Checkpointer: Agent 执行到哪里了？
2. PostgreSQL Store: Agent 长期记住了什么？
3. Redis: 运行中的任务如何协调和通信？

- ❗注意：
  1. 第一种模式并不需要 Redis。你可以只使用 PostgreSQL，也可以根据自己的并发任务、消息通信需求增加 Redis。
  2. 第二种生产部署则需要按照 Agent Server 对应版本的基础设施要求配置 PostgreSQL、Redis 等组件。

## 八、自主可控性

<img src="./img/langGraph-6.1-自主部署AIAgent架构.png" alt="自主部署AIAgent架构" width=800 />

❗ Agent Server 并不是必须引入的组件。

### 8.1 性能和扩展性有什么区别？

| 维度       | 直接调用 Graph           | Agent Server               |
| ---------- | ------------------------ | -------------------------- |
| 调用开销   | 进程内调用，较低         | 多一次网络调用             |
| 部署复杂度 | 较低                     | 较高                       |
| 横向扩展   | 扩展 FastAPI 实例        | 可独立扩展 Agent Server    |
| 资源隔离   | 与 FastAPI 共享进程资源  | 独立进程资源               |
| 长任务管理 | 需要自己设计             | 官方提供运行管理机制       |
| 故障隔离   | 相对较弱                 | 相对较好                   |
| 运维复杂度 | 需要自己维护业务运行体系 | 需要维护 Server 和基础设施 |

- 模式一：
  1. FastAPI 本身承担业务请求和 Agent 执行任务。
  2. 如果 Agent 运行耗时较长、模型调用较多，可能影响 FastAPI 的资源管理和扩展。

- 模式二：
  1. 业务 API 和 Agent 运行环境分离，可以独立扩展。
  2. 这里的 Worker 是运行架构的示意，实际进程和任务分配方式由 Agent Server 的部署配置决定。

### 8.2 建议

先采用 方案 A：FastAPI 直接调用 LangGraph。

将来如果发现自己维护 Thread、Run、Stream 的成本太高，可以把 Agent Runtime Service 替换成 Agent Server 的 SDK 客户端。上层业务 API 尽量不变。

```text
AgentRuntimeService
       │
       ├── LocalGraphRuntime
       │      └── 直接调用 graph.ainvoke()
       │
       └── ServerRuntime
              └── 调用 Agent Server API
```

### 8.3 最后一个关键问题：不要把 FastAPI 和 Agent Server 的职责混淆

| 责任                  | 归属                       |
| --------------------- | -------------------------- |
| 用户认证              | FastAPI                    |
| JWT                   | FastAPI                    |
| RBAC                  | FastAPI                    |
| 企业多租户            | FastAPI                    |
| 用户与 Agent 绑定     | FastAPI                    |
| 业务数据权限          | FastAPI                    |
| Graph 工作流          | LangGraph                  |
| Agent 执行            | LangGraph                  |
| Thread / Run 运行管理 | 自己实现或 Agent Server    |
| Checkpoint            | LangGraph                  |
| 长期记忆              | LangGraph Store / 自建存储 |
| Trace / Audit         | 自建或外部可观测系统       |

尤其不要因为用了 Agent Server，就让前端直接持有 Agent Server 的访问权限。

除非你专门设计了身份认证、权限映射和租户隔离，否则容易出现越权访问。

## 九、总结：这篇文档真正需要掌握什么？

| 知识点           | 需要掌握的内容            |
| ---------------- | ------------------------- |
| LangGraph CLI    | 创建、运行和构建项目      |
| langgraph.json   | 定义 Graph 入口和依赖     |
| Editable Install | 本地源码可编辑安装        |
| Agent Server     | 将 Graph 服务化           |
| Assistant        | Graph 的运行配置实例      |
| Thread           | 会话上下文                |
| Run              | 一次执行任务              |
| Studio           | 可视化调试工具            |
| Python SDK       | 通过代码调用 Agent Server |
| Stream           | 实时接收执行事件          |
| langgraph dev    | 本地开发运行              |
| langgraph up     | Docker 方式运行           |

```text
  LangGraph Application
      │
      ├── langgraph.json
      ├── Python Dependencies
      ├── Environment Variables
      │
      ▼
  Agent Server
      │
      ├── Assistant
      ├── Thread
      ├── Run
      ├── Checkpoint
      └── Stream
      │
      ▼
  Deployment
      │
      ├── Local
      ├── Docker
      ├── Self-hosted
      └── Cloud
```

- Graph API：解决 Agent 怎么执行。
- Agent Server：解决 Agent 怎么作为服务运行。
- Deployment：解决 Agent 服务在哪里运行、如何维护。

## 一句话

模式一是你自己建造 Agent 运行管理体系，LangGraph 提供执行引擎。

模式二是你使用 LangGraph 官方提供的 Agent 运行管理体系，FastAPI 负责业务管理。

### 后续

建议按照这个顺序继续：

1. Application Structure：理解 langgraph.json、项目结构、Graph 注册机制。
2. Local Development & Testing：理解 langgraph dev 和 langgraph up 的区别。
3. Agent Server API：深入 Assistant、Thread、Run、Store。
4. Persistence：理解 Checkpointer、PostgreSQL、Redis。
5. Deployment Options：学习 Docker、自托管和云部署。
6. Studio：最后研究可视化调试工具及其平台依赖。
