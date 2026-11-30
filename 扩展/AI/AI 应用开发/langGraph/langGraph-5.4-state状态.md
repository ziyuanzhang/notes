# langGraph-5.4-state状态

State（状态）如何定义、节点如何更新状态，以及 LangGraph 如何处理多个节点产生的状态更新。

- 这篇文档可以归纳为九个核心问题：
  1. State 是什么，承担什么职责？
  2. 为什么需要 State Schema？
  3. TypedDict、Pydantic、dataclass 如何选择？
  4. 节点如何读取和更新 State？
  5. Reducer 如何决定状态更新方式？
  6. Overwrite 如何绕过 Reducer？
  7. Input Schema、Output Schema、Overall State 如何分工？
  8. Private State 是否真正私有？
  9. State 的设计如何影响系统的自主可控性？

## 一、概念理解

### 1. State 是什么？

State 是 LangGraph 工作流中的共享状态数据结构。

- 它主要负责：
  - 保存工作流执行过程中产生的数据。
  - 为节点提供统一的数据读取入口。
  - 接收节点返回的数据更新。
  - 通过 Reducer 决定新旧数据如何合并。

可以把它理解成一个工作流级别的共享数据容器。

### 2. State 的三种定义方式

| 类型               | 特点               | 适用场景                 |
| ------------------ | ------------------ | ------------------------ |
| TypedDict          | 轻量级类型声明     | 大多数 Graph             |
| Pydantic BaseModel | 支持运行时数据校验 | 需要输入校验             |
| dataclass          | Python 原生数据类  | 需要结构化数据，关注性能 |

## 二、为什么需要 State？

- 解决以下问题
  - 节点之间耦合增加。
  - 数据传递关系不清晰。
  - 并行节点的数据合并难以管理。
  - 状态持久化和恢复不容易统一。

LangGraph 通过 State 统一管理这些数据。

❗ State 并不是简单的 Python 全局变量。它是 LangGraph 图执行模型中的状态通道集合，更新、合并和持久化都受到 Graph Runtime 的管理。

## 三、层级关系

<img src="./img/langGraph-5.4-state状态层级.png" alt ="state状态层级" width=800 />

- Checkpoint 和 State 不是同一个概念。
  - State：当前图执行过程中使用的数据状态。
  - Checkpoint：持久化保存的状态快照及相关执行信息。

State 是运行时的数据基础，Checkpoint 则负责持久化与恢复。

## 四、工作原理

节点返回的数据，并不是直接替换整个 State，而是交给 LangGraph 按字段处理更新。

### 4.1 节点如何读取和更新 State？

- 这里有三个重要规则：
  1. 节点的第一个参数是 State。
  2. 节点返回字典，表示需要更新哪些字段。
  3. 节点应该返回更新数据，而不是直接修改 State。

❗ 因为 LangGraph 需要统一接收节点的更新结果，才能按照 Reducer 规则处理数据，尤其是并行节点的状态更新。

### 4.2 Reducer：状态更新的核心机制

它决定：当节点返回一个字段的新值时，应该如何与原来的值处理？

- 默认情况下：
  - 没有定义 Reducer：新值替换旧值。
  - 定义了 Reducer：按照指定函数合并新旧值。

* 定义 Reducer
  如果希望 messages 自动追加，而不是覆盖，可以使用 Annotated。

  ```python
  from typing_extensions import TypedDict, Annotated
  from operator import add

  class State(TypedDict):
      messages: Annotated[list, add]
      answer: str
  ```

### 4.3 add_messages：专门处理消息的 Reducer

LangGraph 还提供了预定义的 MessagesState：

```python
# -- 1 ----------------
from typing_extensions import TypedDict, Annotated
from langchain.messages import AnyMessage, AIMessage
from langgraph.graph.message import add_messages

class State(TypedDict):
    messages: Annotated[list[AnyMessage], add_messages]
    extra_field: int

def node(state: State):
    return {
        "messages": [AIMessage("Hello!")],
        "extra_field": 10
    }
# -- 2 MessagesState-------------------------------
from langgraph.graph import MessagesState

class State(MessagesState):  # 它已经包含了：  messages: Annotated[list[AnyMessage], add_messages]
    extra_field: int
```

### 4.4 Overwrite：绕过 Reducer

空列表不等于清空列表。

```python
from langgraph.types import Overwrite

def clear_errors(state: State):
    return {
        "errors": Overwrite([]) # 这时 LangGraph 会跳过 Reducer，直接替换字段值。
    }
```

- Overwrite 和 Reducer 的区别

| 对比             | Reducer    | Overwrite            |
| ---------------- | ---------- | -------------------- |
| 是否调用 Reducer | 是         | 否                   |
| 是否合并旧值     | 根据规则   | 不合并               |
| 是否直接替换     | 不一定     | 是                   |
| 主要用途         | 追加、合并 | 清空、重置、强制替换 |

❗还有一个重要限制：

1. 当多个节点在同一个 super-step 并行执行时，同一个 State 字段只能有一个节点使用 Overwrite。
2. 如果多个节点同时对同一字段执行 Overwrite，会触发 InvalidUpdateError。
3. 而且 Overwrite 会丢弃该 super-step 中其他节点对这个字段的普通更新。

因此，不要把 Overwrite 当成普通更新方式使用。

## 五、代码解读：State 的输入、输出和内部数据

### 5.1 Input Schema(定义外部输入)、Overall State(定义图内部共享状态)、Output Schema(定义最终返回字段)

```python
from typing_extensions import TypedDict
from langgraph.graph import StateGraph, START, END

class InputState(TypedDict):
    question: str

class OutputState(TypedDict):
    answer: str

class OverallState(InputState, OutputState):
    pass

def answer_node(state: InputState):
    return {
        "answer": "bye",
        "question": state["question"]
    }

builder = StateGraph(
    OverallState,
    input_schema=InputState,
    output_schema=OutputState
)

builder.add_node(answer_node)
builder.add_edge(START, "answer_node")
builder.add_edge("answer_node", END)

graph = builder.compile()

result = graph.invoke({"question": "hi"})
```

❗Output Schema 并不会改变内部 State 的内容，它控制的是 invoke() 返回的数据范围。

### 5.2 Private State：节点之间的私有数据

Private State 并不是 Python 变量级别的私有属性，而是通过节点 Schema 区分数据读写范围的一种设计方式。

```python
# -- 1. 定义Schema --------------------------
class OverallState(TypedDict):
    a: str

class Node1Output(TypedDict):
    private_data: str

class Node2Input(TypedDict):
    private_data: str
# -- 2.定义节点 -----------------------------------------
def node_1(state: OverallState) -> Node1Output:
    return {
        "private_data": "set by node_1"
    }

def node_2(state: Node2Input) -> OverallState:
    return {
        "a": "set by node_2"
    }

def node_3(state: OverallState) -> OverallState:
    return {
        "a": "set by node_3"
    }
# -- 3.构建 ------------------------------------------
builder = StateGraph(OverallState).add_sequence(
    [node_1, node_2, node_3]
)

builder.add_edge(START, "node_1")

graph = builder.compile()
# -- 4.运行： -------------------------------------------------
response = graph.invoke({
    "a": "set at start"
})
```

- 执行过程：

```text
初始状态：
{"a": "set at start"}

Node 1:
输入 {"a": "set at start"}
输出 {"private_data": "set by node_1"}

Node 2:
输入 {"private_data": "set by node_1"}
输出 {"a": "set by node_2"}

Node 3:
输入 {"a": "set by node_2"}
输出 {"a": "set by node_3"}

最终输出：
{"a": "set by node_3"}
```

### 5.3 Private State 的一个重要陷阱：Streaming

- 原因：
  - Input Schema 限制输入。
  - Output Schema 限制 invoke 返回结果。
  - Private Schema 用于节点之间的数据访问设计。
  - Values Streaming 默认输出完整 State Channels。
    所以：

❗重要： Private State 不等于数据保密。

- 如果只想查看每个节点产生的更新，而不是完整累积状态，可以使用：`stream_mode="updates"`

### 5.4 Pydantic：运行时校验

```python
from pydantic import BaseModel

class OverallState(BaseModel):
    a: str
# -------------------------
builder = StateGraph(OverallState)
# -----------------
graph.invoke({"a": "hello"}) # -->正常
graph.invoke({"a": 123}) # -->报错
```

- 文档特别指出三个限制：
  1. Graph 的输出不是 Pydantic 模型实例。
  2. 运行时校验只发生在第一个节点的输入处，不会自动校验后续节点和输出。
  3. Pydantic 递归校验可能影响性能。

## 七、对比：几个容易混淆的概念

### 7.1 TypedDict、Pydantic、dataclass

| 对比       | TypedDict  | Pydantic     | dataclass    |
| ---------- | ---------- | ------------ | ------------ |
| 主要用途   | 类型声明   | 数据校验     | 数据结构     |
| 运行时校验 | 无         | 有（受限）   | 无自动校验   |
| 性能开销   | 低         | 相对较高     | 低           |
| 灵活性     | 高         | 高           | 高           |
| 文档推荐   | 大多数场景 | 需要输入校验 | 性能敏感场景 |

### 7.2 Reducer、Overwrite、默认更新

| 机制      | 行为                   | 例子                 |
| --------- | ---------------------- | -------------------- |
| 默认更新  | 覆盖旧值               | answer = "新答案"    |
| Reducer   | 按规则合并             | messages = old + new |
| Overwrite | 跳过 Reducer，直接替换 | Overwrite([])        |

- 记住一句话：
  - 默认更新：替换。
  - Reducer：合并。
  - Overwrite：强制替换，绕过合并。

### 7.3 Input Schema、Output Schema、Private State

| 概念          | 解决的问题               |
| ------------- | ------------------------ |
| Input Schema  | 外部允许传入什么数据     |
| Overall State | Graph 内部有哪些共享状态 |
| Output Schema | 最终返回什么数据         |
| Private State | 节点之间如何组织中间数据 |

Output Schema 是输出过滤，Private State 是内部数据组织，两者都不是安全权限控制。

## 九、总结

### 9.1 整篇文档的知识地图

LangGraph State 知识体系

1. State Schema：定义状态

   TypedDict / Pydantic / dataclass

2. Node：读取和更新状态

   node(state) → return updates

3. Reducer：控制更新方式

   默认覆盖 / 自定义合并 / add_messages

4. Overwrite：强制替换

   绕过 Reducer

5. Schema 边界：控制数据范围

   Input / Overall / Output / Private

6. 运行时校验：验证输入

   Pydantic 的能力与限制

7. Streaming：观察状态变化

   values / updates / output_keys

### 9.2 最值得记住的六个知识点

1. State 是 Graph 内部共享的数据结构，节点通过它传递数据。
2. Node 返回的是状态更新，而不是直接修改整个 State。
3. Reducer 决定字段更新规则，没有 Reducer 默认覆盖，有 Reducer 按规则合并。
4. Overwrite 可以绕过 Reducer，适合清空、重置和强制替换。
5. Input、Output、Overall、Private Schema 各有职责，可以分离外部输入、内部数据和最终输出。
6. Private State 不等于安全隔离，Streaming 默认仍可能暴露私有通道。

### 最终理解

State 定义数据，Node 产生更新，Reducer 决定合并规则，Schema 决定数据边界，Checkpoint 负责持久化。
