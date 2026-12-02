# langGraph-5.7-节点配置

LangGraph Graph API 中的 节点运行时配置、重试、超时、错误处理、全局默认配置、执行信息和节点缓存。

- Graph API：如何组织整个工作流。
- State：节点之间如何共享数据。
- Edge / Command：节点执行完之后，下一步去哪里。
- Send：如何动态分发多个任务。
- Fault tolerance：节点执行失败时如何恢复。
- Configure nodes：节点应该以什么配置、什么策略、什么限制来执行？

❗核心认识：Node 不只是一个 Python 函数，还可以附带一组执行策略。

## 一、概念理解

- Runtime configuration: 运行时动态传入参数
- Retry policies: 节点失败后自动重试
- Node timeouts: 限制节点执行时间
- Error handlers: 重试耗尽后执行错误处理
- Node defaults: 为整个 Graph 设置节点默认策略
- Execution info: 获取当前节点执行信息
- Server info: 获取 Agent Server 部署信息
- Drain state: 感知优雅关闭请求
- Node caching: 缓存节点执行结果

### 1.1 先区分四个概念

1. State(业务状态): State 存放 图执行过程中需要共享和更新的数据。
2. Runtime Context(运行时上下文): Context 存放"本次运行时"需要传入的 外部信息、配置和依赖，不需要作为图的业务状态不断传递。
3. Runtim(运行时环境): 图运行时的执行环境(是个对象)，负责把 Context、执行能力和运行时信息提供给节点。
   - Runtime 是 LangGraph 在执行节点时提供的运行时对象。
   - 它不是业务状态，也不是单纯的配置容器。
   - 它为节点提供访问运行时能力的入口。

4. Node Policy(节点执行策略): Policy 控制节点如何执行，例如失败重试、超时和缓存。

- Runtime 可以提供的能力包括
  1. runtime.context: 获取本次运行的 Context
  2. runtime.store: 访问跨运行共享的长期存储
  3. runtime.config: 获取 Runnable 配置
  4. runtime.stream_writer: 向自定义流发送数据
  5. runtime.execution_info: 获取执行相关信息

  ```python
  def my_node(state: State, runtime):
      # 访问 Context
      user_id = runtime.context.user_id

      # 访问 Store
      store = runtime.store

      # 访问执行配置
      config = runtime.config

      return {
          "answer": f"Hello {user_id}"
      }
  ```

  Runtime 解决的是：节点执行时，可以使用哪些运行时能力？

#### State vs Context vs Runtime

| 对比              | State                | Context          | Runtime             |
| ----------------- | -------------------- | ---------------- | ------------------- |
| 核心职责          | 业务状态             | 运行上下文       | 运行时能力          |
| 主要来源          | 工作流输入及节点更新 | 调用方           | LangGraph 运行环境  |
| 是否动态更新      | 是                   | 通常不更新       | 由运行环境管理      |
| 节点是否可以读取  | 是                   | 通过 Runtime     | 是                  |
| Checkpoint 持久化 | 可以                 | 不自动持久化     | 不作为 State 持久化 |
| 典型内容          | 问题、答案、检索结果 | 用户、租户、权限 | Store、配置、流输出 |

## 二、层级关系

<img src="./img/langGraph-5.7-State_Context_Runtime.png" alt="State_Context_Runtime" width=800>

Context 通常通过 Runtime 暴露给节点，而 State 是节点函数的独立输入参数。

<img src="./img/langGraph-5.7-层级关系.png" alt="层级关系" width=800>

## 三、工作原理

```python
from typing import TypedDict
from dataclasses import dataclass

from langgraph.graph import StateGraph, START, END
from langgraph.runtime import Runtime

# 1. State：工作流业务状态
class State(TypedDict):
    question: str
    answer: str

# 2. Context：本次运行的上下文
@dataclass
class Context:
    user_id: str
    model_name: str

# 3. Node：同时使用 State 和 Runtime
def answer_node(state: State, runtime: Runtime[Context]):
    user_id = runtime.context.user_id
    model_name = runtime.context.model_name
    return {
        "answer": (
            f"用户 {user_id} 使用模型 {model_name}，"
            f"问题是：{state['question']}"
        )
    }

# 4. 构建 Graph
builder = StateGraph(
    State,
    context_schema=Context,
)

builder.add_node("answer", answer_node)
builder.add_edge(START, "answer")
builder.add_edge("answer", END)

graph = builder.compile()

# 5. 执行 Graph
result = graph.invoke(
    {"question": "什么是 LangGraph？"},
    context=Context(
        user_id="user_001",
        model_name="gpt-6",
    ),
)

print(result)
```

```text
graph.invoke()
    │
    ├── 输入 State
    │     └── question
    │
    ├── 输入 Context
    │     ├── user_id
    │     └── model_name
    │
    ▼
LangGraph Runtime
    │
    ▼
answer_node(state, runtime)
    │
    ├── state["question"]
    │
    ├── runtime.context.user_id
    │
    └── runtime.context.model_name
    │
    ▼
return {"answer": ...}
    │
    ▼
更新 State
    │
    ▼
graph.invoke() 返回最终 State
```

LangGraph 会根据节点函数的参数签名注入对应的数据。

- state：当前图状态。
- runtime：运行时对象。

### 3.1 Runtime Configuration：运行时配置

在调用 Graph 时动态传递参数，而不是把这些参数放入 State。

| 对比                 | State              | Runtime Context        |
| -------------------- | ------------------ | ---------------------- |
| 主要用途             | 业务状态           | 本次运行配置           |
| 定义方式             | State Schema       | Context Schema         |
| 获取方式             | state["key"]       | runtime.context["key"] |
| 更新方式             | 节点返回更新       | 调用 Graph 时传入      |
| 是否作为业务状态传递 | 是                 | 否                     |
| 典型内容             | 用户问题、检索结果 | 模型选择、Prompt 配置  |

State 负责记录 Graph 执行过程中发生了什么；Context 负责告诉 Graph 本次运行应该采用什么配置。

- LangGraph 会根据节点函数的参数签名注入对应的数据。
  - state：当前图状态。
  - runtime：运行时对象。
  - 而：`runtime.context`: 才是读取 Runtime Context 的入口。

context_schema 主要用于定义和约束上下文结构，TypedDict 本身不等于运行时完整的数据校验机制，调用时仍然需要保证参数合法。

### 3.2 Retry Policies：节点重试

当 Node 执行失败时，根据 RetryPolicy 决定是否重新执行。

- 适用于：
  - LLM API 暂时不可用。
  - 数据库连接异常。
  - 第三方 HTTP 服务短暂故障。
  - 网络请求失败。

```python
from langgraph.types import RetryPolicy

builder.add_node(
    "model",
    model_node,
    #  retry_policy=RetryPolicy(),  1. 默认
    retry_policy=RetryPolicy(   # 2. 自定义重试策略
        max_attempts=3,
        retry_on=ConnectionError,
    ),
)
```

1. 基本用法: 不传参数，使用默认 RetryPolicy 配置。默认重试策略 default_retry_on 并不是所有异常都会重试。
   - 默认排除的异常包括：
     - ValueError
     - TypeError
     - ArithmeticError
     - ImportError
     - LookupError
     - NameError
     - SyntaxError
     - RuntimeError
     - ReferenceError
     - StopIteration
     - StopAsyncIteration
     - OSError

   - 对于 requests 和 httpx 等常见 HTTP 库，文档还特别指出：默认策略只对 HTTP 5xx 状态码进行重试。

2. 自定义重试策略:
   - max_attempts: 最大尝试次数
   - retry_on: 哪些异常触发重试

❗重试不等于所有失败都能恢复(节点内部如果已经产生外部副作用，例如扣款、发送邮件，重试可能再次触发副作用，因此必须设计幂等机制。)。
❗Retry 是重新执行同一个 Node，不是重新执行整个 Graph。

### 3.3 Node Timeouts：节点超时【❗异步有效，同步报错】

限制单次异步 Node 执行的时间。

```python
import asyncio

async def call_model(state):
    await asyncio.sleep(2)
    return {"value": "done"}

builder.add_node(
    "model",
    call_model,
    timeout=1.0,
)
# 1. 数字：秒 【超时时间，秒】
timeout=30

# 2. timedelta【使用时间对象】
timeout=timedelta(seconds=30)

# 3. TimeoutPolicy【分别配置运行和空闲时间限制】
timeout=TimeoutPolicy(
    run_timeout=120, # 节点运行总时间限制。
    idle_timeout=30, # 节点长时间没有活动时的限制。
)
```

- 这里有几个非常重要的边界：
  1. Timeout 只适用于异步节点。
  2. 给同步节点设置 timeout 会在编译时失败。
  3. 超时异常是 NodeTimeoutError，不是 Python 内置的 TimeoutError。
  4. 每次重试都会重新计算超时时间。
  5. 超时的执行尝试不会提交其缓冲的 State 更新。

❗超时不等于底层外部操作一定停止。

### Timeout 与 Retry 的关系

Timeout 控制单次尝试的时间，Retry Policy 控制最多尝试多少次。

### 3.4 Error Handlers：错误处理器

当节点执行失败，并且所有重试都已经耗尽之后，执行 Error Handler。

```python
from langgraph.errors import NodeError
from langgraph.types import Command, RetryPolicy

def payment_error_handler(
    state: State,
    error: NodeError,
) -> Command:

    return Command( # 可以通过 Command 控制图的后续执行。
        update={
            "status": f"compensated: {error.error}"
        },
        goto="finalize",
    )

builder.add_node(
    "charge_payment",
    charge_payment,
    retry_policy=RetryPolicy(
        max_attempts=3,
        retry_on=ConnectionError,
    ),
    error_handler=payment_error_handler,
)
```

- 执行过程：

```text
  执行 charge_payment
      ↓
  节点执行失败
      ↓
  RetryPolicy：重新尝试
      ↓
  重试次数耗尽
      ↓
  Error Handler 接收 State 和 NodeError
      ↓
  Command 更新状态并跳转 finalize
```

Command 不仅可以在普通 Node 中控制流转，也可以在错误处理器中执行恢复分支。

### 3.5 Node Defaults：全局节点默认配置

如果 Graph 有几十个节点，每个节点都要设置重试、超时，就会出现大量重复配置。

```python
from langgraph.types import RetryPolicy, TimeoutPolicy

builder = (
    StateGraph(State)
    .set_node_defaults(
        retry_policy=RetryPolicy(max_attempts=3),
        timeout=TimeoutPolicy(run_timeout=30),
        error_handler=fallback_handler,
    )
    .add_node("a", node_a)
    .add_node(
        "b",
        node_b,
        retry_policy=RetryPolicy(max_attempts=5),
    )
    .add_edge(START, "a")
)

graph = builder.compile()
```

- 这里：
  - 节点 A：使用默认重试次数 3。
  - 节点 B：自己设置重试次数 5，覆盖全局默认值。

- 优先级： 节点级配置 > Graph 级默认配置

| 配置项        | 默认值应用范围               |
| ------------- | ---------------------------- |
| retry_policy  | 所有节点，包括 Error Handler |
| timeout       | 所有节点，包括 Error Handler |
| cache_policy  | 仅普通节点                   |
| error_handler | 仅普通节点                   |

- 为什么 cache_policy 和 error_handler 不应用于 Handler？
  - Handler 自己不应该再被自己的错误处理器捕获。
  - 不建议缓存 Error Handler 的结果, 缓存 Handler 的结果可能导致异常恢复逻辑不安全。

另外，Graph 默认配置不会自动继承到子图。这意味着子图有自己的节点配置体系，需要单独设置。

### 3.6 【runtime】Execution Info：获取节点执行信息

`runtime.execution_info` 获取当前执行的元信息。

| 属性                    | 类型         | 含义                        |
| ----------------------- | ------------ | --------------------------- |
| thread_id               | str / None   | 当前 Thread ID              |
| run_id                  | str / None   | 当前 Run ID                 |
| checkpoint_id           | str          | 当前 Checkpoint ID          |
| checkpoint_ns           | str          | Checkpoint(检查点) 命名空间 |
| task_id                 | str          | 当前任务 ID                 |
| node_attempt            | int          | 当前节点执行次数            |
| node_first_attempt_time | float / None | 第一次执行的时间戳          |

- 这里要区分：
  - thread_id：标识一个持续的执行线程，常用于对话会话【会话线程-多次对话】。
  - run_id：标识一次 Graph 运行【运行实例-图的单次调用】。
  - task_id：标识一次节点任务【节点任务-图中某个节点的单次执行】。
  - node_attempt：标识当前节点任务的尝试次数。

- thread_id (1) → run_id (N) → task_id (N)6

```python
# -- 示例 --------------------
def my_node(state: State, runtime: Runtime):
    info = runtime.execution_info
    if info is not None and info.node_attempt > 1:
        return {
            "result": call_fallback_api()
        }
    return {
        "result": call_primary_api()
    }
```

- Execution Info 不只是用来打印日志，也可以影响节点业务决策。

### 3.7 【runtime】Server Info：获取服务端信息 【❗和 LangSmith Agent Server 强绑定】

- `runtime.server_info`：
  - assistant_id: 当前部署的 Assistant ID
  - graph_id： 当前部署的 Graph ID
  - user： 当前经过认证的用户

在本地开发、测试环境中，通常会得到 None。

### 3.8 【runtime】Drain State：优雅关闭

Drain 可以理解为：通知正在运行的 Graph：服务准备关闭，尽量不要再启动昂贵的新工作。

### 3.9 Node Caching：节点缓存

## 四、工作原理

## 五、

## 六、

## 七、
