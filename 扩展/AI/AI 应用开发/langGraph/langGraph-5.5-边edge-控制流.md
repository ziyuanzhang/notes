# langGraph-5.5-边edge-控制流

如何利用 Edge 把多个 Node 组织成顺序执行、并行执行、条件分支和循环执行的工作流？

<img src="./img/langGraph-5.5-控制流.png" alt='控制流' width=800 />

## 一、概念理解

## 1.1 什么是 Build with the Graph API？

通过 Node 定义任务，通过 Edge 定义任务之间的执行关系，最终形成一个能够顺序执行、并行执行、条件跳转和循环运行的有向图。

Graph API 不只是把 Python 函数连接起来，而是提供了一套执行调度机制。

### 1.2 本篇的四种控制流

<img src="./img/langGraph-5.5-边edge-四种控制流.png" alt="四种控制流" width=800/>

## 二、为什么需要？

它把原本散落在 Python 代码中的控制流，变成了显式、可管理、可持久化的图结构。

## 三、层级关系

### 3.1 Graph API 的整体层级

```text
Graph API
│
├── 1. 图结构层（Graph Structure）
│   │
│   ├── StateGraph
│   │
│   ├── Node
│   │   └── add_node()
│   │
│   └── Edge
│       ├── add_edge()
│       ├── add_conditional_edges()
│       ├── START
│       └── END
│
├── 2. 执行控制层（Execution Control）
│   │
│   ├── 顺序执行 Sequence
│   ├── 并行执行 Parallel
│   ├── 条件路由 Conditional Routing
│   ├── 循环执行 Loops
│   ├── 动态任务分发 Send
│   ├── 控制流命令 Command
│   └── 延迟执行 defer
│
├── 3. 状态管理层（State Management）
│   │
│   ├── State Schema
│   ├── Node State Update
│   ├── Reducer
│   └── State Merge
│
└── 4. 运行时与执行保护
    │
    ├── compile()
    ├── invoke() / ainvoke()
    ├── recursion_limit
    ├── RemainingSteps
    └── Checkpointer
```

### 3.2 四种控制流分别属于什么关系？

| 控制流   | 使用的 API              | 主要作用         |
| -------- | ----------------------- | ---------------- |
| 顺序执行 | add_edge()              | 固定先后关系     |
| 并行执行 | 多条 add_edge()         | 多个节点并发调度 |
| 条件分支 | add_conditional_edges() | 运行时选择目标   |
| 循环执行 | Edge + Conditional Edge | 重复执行直到退出 |

Sequence、Parallel、Branch、Loop 并不是四种不同的图类型，而是通过不同的 Edge 组合出来的执行模式。

## 四、工作原理

### 4.1 Sequence：顺序执行

```python
builder.add_edge(START, "step_1")
builder.add_edge("step_1", "step_2")
builder.add_edge("step_2", "step_3")
# -- 快捷写法:add_sequence() -----------------------------
builder = StateGraph(State).add_sequence(
    [step_1, step_2, step_3]
)

builder.add_edge(START, "step_1")
```

### 4.2 Parallel：并行执行

```text
        ┌── B ──┐
START → A       ├→ D → END
        └── C ──┘
```

B 和 C 并不是简单地由 A 依次调用，而是在同一个 super-step 中被调度执行。

#### 什么是 Super-step？

LangGraph 采用基于 Pregel 思想的执行模型。

先把 Super-step 理解为：❗图执行过程中的一个调度轮次，在同一轮次中，符合执行条件的多个节点可以并行运行。

<img src="./img/langGraph-5.5-并行执行时间线.png" alt="并行执行时间线" width=800/>

- 三个关键点
  1. B 和 C 读取的是同一轮开始时的
  2. 并行节点的 State Update 需要合并。
     - 注意：B 和 C 的更新顺序不保证固定，因此也可能是：

  3. 当 B 和 C 都完成后，D 才会执行。

- 这就是标准的 Fan-out / Fan-in：
  - Fan-out：一个节点分发多个并行任务。
  - Fan-in：多个并行任务汇聚到一个节点。

#### 4.2.1 一个特别重要的区别：多条边 vs 列表边

```python
# -- 多条边 ------
builder.add_edge("b", "d")
builder.add_edge("c", "d")
# -- 列表边 ------
builder.add_edge(["b", "c"], "d")
```

| 对比         | 两条独立边               | 列表形式的边               |
| ------------ | ------------------------ | -------------------------- |
| 写法         | b → d、c → d             | [b,c] → d                  |
| 触发方式     | 任一上游节点完成即可触发 | 列表中的所有节点完成才触发 |
| D 执行次数   | 可能多次                 | 一次                       |
| 分支未被选中 | 仍可能由其他边触发       | D 不会执行                 |

### 4.3 defer=True：延迟节点执行

`builder.add_node(d, defer=True)`
它解决的是另一类问题：不管某个节点的 直接上游 是否已经完成，都先等待图中其他待执行任务完成，再执行这个节点。

```text
          ┌── B → B2 ───┐
START → A ┤             ├→ D
          └── C ────────┘
```

- 其中：
  - B 和 C 同一轮执行。
  - B 完成后还需要执行 B2。
  - C 完成后暂时没有后续任务。
  - D 虽然已经具备部分触发条件，但使用 defer=True 后会继续等待。
  - 等 B2 也完成，且图中没有其他待执行任务时，D 才执行。

❗defer=True 不是只等待 D 的上游节点，而是等待图中其他待执行任务全部完成。

另外，使用 Send 直接发送任务到 D，仍然可以单独触发 D。

### 三种汇聚方式对比

| 机制       | 等待条件               | 适用场景                 |
| ---------- | ---------------------- | ------------------------ | --- |
| 独立 Edge  | 任一对应上游完成       | 分支独立触发             |
| 列表 Edge  | 所列节点全部完成       | 固定分支汇               | 聚  |
| defer=True | 图中其他待执行任务完成 | 分支长度不一致、动态分支 |

### 4.4 Conditional Edges：条件路由

条件函数本身不负责执行节点，它只负责决定下一个执行目标。

### 4.5 Loops：循环执行

- 循环实际上就是：
  1. 普通 Edge 构成回边。
  2. Conditional Edge 判断是否继续。
  3. END 负责退出。

### 为什么循环特别适合 Agent？

```text
用户提出问题
    ↓
LLM 分析
    ↓
是否需要工具？
    ├── 不需要 → 返回答案
    │
    └── 需要 → 调用工具
                 ↓
              获取结果
                 ↓
              LLM 再次分析
                 ↓
              是否需要继续？
```

这正是一个带条件退出的循环。

### 4.6 recursion_limit：循环保护【 限制图执行的最大步数 】

```python
from langgraph.errors import GraphRecursionError

try:
    result = graph.invoke(
        inputs,
        {"recursion_limit": 10}
    )
except GraphRecursionError:
    print("Recursion Error")
```

recursion_limit 不是 Python 函数的递归深度，也不是允许某个 Node 调用多少次。❗它限制的是 LangGraph 的 Super-step 数量 (限制一次图运行最多推进多少个执行轮次)。

并行节点在同一个 Super-step 中执行，不会因为有三个并行节点就简单地算成三个 Super-step。

### 4.7 RemainingSteps：主动控制循环退出 ，❗依赖 recursion_limit

```python
from langgraph.managed.is_last_step import RemainingSteps

class State(TypedDict):
    messages: Annotated[list, operator.add]
    remaining_steps: RemainingSteps

# ① 在 reasoning_node 内部
def reasoning_node(state: State):
    remaining = state["remaining_steps"]
    if remaining <= 2: # 兜底保护
        return {"messages": ["Approaching limit, wrapping up..."]}
    return {"messages": ["thinking..."]}

# ② 在条件边 route_decision 里
def route_decision(state: State):
    if state["remaining_steps"] <= 2: # 路由决策
        return "fallback_node" # 构建图时，记得在 fallback_node 后连向 END
    return "reasoning_node"

# ...
result = graph.invoke({"messages": []}, {"recursion_limit": 10})
#  ② route_decision 先判断
#    ├─ remaining > 2  → 去 reasoning_node → ① 再判断一次（此时通常 >2，正常 thinking）
#    └─ remaining <= 2 → 直接去 fallback_node  （reasoning_node 根本不会跑，① 不会触发）
```

### 两种保护机制

| 对比             | RemainingSteps | GraphRecursionError  |
| ---------------- | -------------- | -------------------- |
| 检测时机         | 达到限制之前   | 达到限制之后         |
| 处理位置         | 图内部         | 图外部               |
| 处理方式         | 条件路由       | try / except         |
| 是否能走备用路径 | 可以           | 当前运行已经异常停止 |
| 适用场景         | Agent 优雅降级 | 最终安全兜底         |

- 建议：生产级 Agent 两种都应该考虑。
  - RemainingSteps：给模型留下收尾、总结、降级的机会。
  - recursion_limit：防止程序出现无限循环。

## 五、demo

```python
import operator
from typing import Annotated, Literal
from typing_extensions import TypedDict

from langgraph.graph import (
    START,
    END,
    StateGraph,
)


class State(TypedDict):
    question: str
    intent: str
    results: Annotated[list[str], operator.add]
    answer: str
    retry_count: int


def classify(state: State):
    return {"intent": "search"}


def db_search(state: State):
    return {"results": ["数据库结果"]}


def kb_search(state: State):
    return {"results": ["知识库结果"]}


def summarize(state: State):
    answer = "综合结果：" + "、".join(state["results"])
    return {"answer": answer}


def evaluate(state: State):
    return {
        "retry_count": state["retry_count"] + 1
    }


def route(state: State) -> Literal["db_search", END]:
    if state["retry_count"] < 2:
        return "db_search"
    return END


builder = StateGraph(State)

builder.add_node(classify)
builder.add_node(db_search)
builder.add_node(kb_search)
builder.add_node(summarize)
builder.add_node(evaluate)

builder.add_edge(START, "classify")

# 初始并行检索
builder.add_edge("classify", "db_search")
builder.add_edge("classify", "kb_search")

# 两个检索节点全部完成后汇总
builder.add_edge(
    ["db_search", "kb_search"],
    "summarize"
)

builder.add_edge("summarize", "evaluate")

# 评估后重新检索，或者结束
def route(state: State):
    if state["retry_count"] < 2:
        return ["db_search", "kb_search"]

    return END

builder.add_conditional_edges("evaluate", route)

graph = builder.compile()
```

- 这段代码体现了三个组合：
  - 并行：两个检索节点同时执行。
  - 汇聚：两个检索节点都完成后才进入汇总。
  - 循环：评估不通过时，再次分发两个检索任务。

不过，真实生产代码还需要在重试时清理或区分上一轮检索结果，避免把历史结果当成新一轮结果。

## 六、能力边界：Send、Command 与 Conditional Edge 的关系

### 6.1 三种控制方式

| 机制             | 主要职责                       | 典型用途                     |
| ---------------- | ------------------------------ | ---------------------------- |
| Conditional Edge | 根据 State 决定执行目标        | 固定节点之间动态路由         |
| Send             | 创建“发送给指定节点的”任务     | 动态 Fan-out / Map-Reduce    |
| Command          | 将 State Update 与控制指令结合 | 节点内部更新状态并决定下一步 |

- Conditional Edge 解决的是去哪个节点；Send 解决的是向哪个节点分发多少个携带不同输入的任务。

- Command：在节点内部决定控制流； Command 将两件事结合：
  1. update：更新 State。
  2. goto：指定后续执行目标。

### 6.2 四种 API 放在一起理解

<img src="./img/langGraph-5.5-四种 API.png" alt="四种 API" width=800  />

❗这里还有一个重要细节：Command(goto=...) 并不会自动取消这个节点已经配置的静态 Edge 或 Conditional Edge。如果两种方式同时配置，可能同时触发多个后续任务。

### 6.3 Async：异步执行能力

Async 并不会自动把所有同步 I/O 转变为异步 I/O。

节点内部仍然需要使用真正支持异步的数据库驱动、HTTP 客户端等。

## 七、能力边界与常见误区

| 常见误区                             | 正确理解                                         |
| ------------------------------------ | ------------------------------------------------ |
| add_sequence() 是一种新执行机制      | 只是顺序 Edge 的快捷写法                         |
| 多条 Edge 一定意味着等待所有节点     | 不一定，列表 Edge 才表达全体汇聚                 |
| 并行节点能够读取彼此实时更新的 State | 同一 Super-step 中不会直接看到对方尚未合并的更新 |
| Reducer 可以保证并行更新顺序         | 不保证                                           |
| defer=True 只等待直接上游            | 它等待图中其他待执行任务完成                     |
| Conditional Edge 只能返回一个节点    | 可以返回多个节点                                 |
| Send 和 Conditional Edge 一样        | Send 可以为每个任务提供独立输入                  |
| Command 完全替代 Conditional Edge    | 两者职责不同，可以共存                           |
| recursion_limit 是函数递归深度       | 它限制图执行的 Super-step                        |
| RemainingSteps 是普通业务 State 字段 | 它是框架提供的 Managed Value                     |
| Async 就代表所有节点自动并行         | 不代表，需要结合图调度与异步 I/O 理解            |

## 八、对比：Graph API 与传统工作流

| 对比维度 | 普通 Python          | LangGraph                  |
| -------- | -------------------- | -------------------------- |
| 顺序任务 | 函数调用             | Edge                       |
| 并行任务 | asyncio / ThreadPool | 并行节点调度               |
| 条件路由 | if / else            | Conditional Edge / Command |
| 循环     | while / for          | 回边 + 条件路由            |
| 动态任务 | 手动创建任务         | Send                       |
| 状态管理 | 变量、对象、字典     | State + Reducer            |
| 持久化   | 自行设计             | Checkpointer               |
| 人工中断 | 自行设计             | Interrupt                  |
| 时间旅行 | 自行设计             | Checkpoint + Replay / Fork |

## 九、总结

### 9.1. 最终应该形成的知识框架

```text
LangGraph Graph API
│
├── State：管理数据
│
├── Node：执行任务
│
└── Edge：控制执行
    │
    ├── add_edge
    │   ├── Sequence
    │   ├── Parallel
    │   └── Fan-in
    │
    ├── add_conditional_edges
    │   ├── Conditional Routing
    │   ├── Dynamic Branching
    │   └── Loop Termination
    │
    ├── Send
    │   └── Dynamic Fan-out
    │
    └── Command
        └── State Update + Routing

执行保护
│
├── defer
├── recursion_limit
├── RemainingSteps
└── GraphRecursionError
```

### 本篇最重要的一句话

Graph API 通过 State 管理数据，通过 Node 执行业务逻辑，通过 Edge 组织控制流；再利用 Super-step、Reducer 和运行时调度机制，实现复杂 Agent 的顺序、并行、条件、循环与动态任务编排。

这就是 LangGraph Graph API 的核心设计思维。

### 9.2 下一步学习建议

Use Send and Command：深入理解动态任务分发、动态输入、Command 路由与控制流。
Configure nodes：学习节点级 Retry、Timeout、Caching。
Visualize your graph：学习图结构可视化。
Persistence / Interrupt / Time Travel：理解生产环境下的持久化、人工审批和恢复。
Streaming：理解图执行过程如何向前端实时输出。
