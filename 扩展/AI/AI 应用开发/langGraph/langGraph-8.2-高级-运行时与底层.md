# langGraph-8.2-高级-运行时与底层(执行引擎)

LangGraph 不是简单地按照代码顺序调用 Python 函数，而是通过 Pregel 将整个应用组织成 Actor + Channel，并按照 Plan → Execute → Update 的周期不断推进。

## 一、概念理解： Runtime 和 Pregel

### 1.1 Runtime（运行时）

可以理解为：一个程序运行过程中，负责调度、执行、状态管理和资源协调的基础设施。

- Python 解释器负责：
  1. 解析代码。
  2. 执行函数。
  3. 管理变量。
  4. 返回结果。

这些都是运行时承担的工作。

LangGraph 也有类似的运行时，只不过它执行的不是简单的函数调用，而是一个由节点、边、状态和通道组成的计算图。这个运行时就是 Pregel

### 1.2 Pregel (执行引擎)

Pregel是 LangGraph 底层执行引擎，名称来源于 Google 提出的 Pregel 大规模图计算模型。

- Pregel 的核心思想是：
  - Actor 负责执行计算。
  - Channel 负责传递数据。
  - 多个 Actor 可以并行执行。
  - 每一轮执行结束后统一更新 Channel。
  - 下一轮执行才能看到上一轮产生的数据。

这就是 BSP 模型的核心。

Graph 是流程描述，Pregel 是流程执行者。

### 总结

- “Runtime（运行时）”是功能层面的描述【类比：岗位名称】；
- “Pregel”是实现该运行时的具体引擎/类的名称【类比：具体干活的】；

Pregel 实现了 LangGraph 的运行时；
写的 StateGraph、Functional API，在编译或创建入口点后，最终得到的都是一个 Pregel 实例对象，由它来实际驱动执行。

你写 StateGraph → 编译 → 得到 Pregel 对象 → 调它运行

## 二、为什么需要 Pregel？

1. 解决节点调度问题【并行】;
2. 解决并行状态更新问题;
   Pregel 采用 Channel 更新机制：

   ```text
   node_b ──┐
            ├──> 收集更新 ──> Reducer ──> 更新 Channel
   node_c ──┘
   ```

   多个节点先产生更新，运行时再统一应用更新规则。

3. 解决循环执行问题
   - Pregel 可以不断启动新的执行轮次，直到：
     - 没有 Actor 需要执行。
     - 达到最大执行步数。
     - 发生错误。
     - 达到超时限制。
     - 应用通过控制流结束执行。
       因此，Pregel 不只是一个函数调用器，而是一个支持循环、并行和持久化的图执行引擎。

## 三、层级关系：LangGraph 整体架构

<img src='./img/langGraph-8.2-LangGraph应用分层架构.png' alt='LangGraph应用分层架构' width=800 />

### 3.1. Actor：执行者

在 LangGraph 中，Actor 对应：`PregelNode`

- Actor 主要有三个职责：

  | 职责      | 说明                       |
  | --------- | -------------------------- |
  | Subscribe | 订阅自己需要读取的 Channel |
  | Read      | 读取 Channel 数据          |
  | Write     | 将执行结果写入 Channel     |

  ```python
  node1 = (
      NodeBuilder()
      .subscribe_only("a")
      .do(lambda x: x + x)
      .write_to("b")
  )
  ```

  读取 Channel a --> 执行 x + x --> 写入 Channel b

Actor 实际上是一个 Runnable，可以由 LangChain 的 Runnable 执行体系执行。

### 3.2 Channel：通信通道

Channel 是 Actor 之间传递数据的基础设施。

```text
  Actor A
     |
     | 写入
     v
  Channel X
     |
     | 读取
     v
  Actor B
```

Channel 不只是一个普通 Python 变量。

- 有三个重要属性：

  | 属性            | 作用                     |
  | --------------- | ------------------------ |
  | Value Type      | 当前存储值的类型         |
  | Update Type     | 写入更新的类型           |
  | Update Function | 如何将新更新应用到当前值 |

  例如：`messages: list[str]`  
  如果采用追加策略：`["hello"] + ["world"]` 结果是：`["hello", "world"]`  
  这就是 Channel 更新规则发挥作用的地方。

## 四、工作原理：Pregel 的三阶段执行模型

Pregel 使用 Bulk Synchronous Parallel（BSP）模型，每一轮执行都包含三个阶段：

<img src='./img/langGraph-8.2-Pregel执行生命周期.png' alt ='Pregel执行生命周期' width=800 />

### 4.1. Plan：确定谁需要执行

```text
        START
          |
          v
          A
        /   \
       v     v
       B     C
        \   /
         v v
          D
```

Pregel 并不是每次都重新执行所有节点。

它根据 Channel 的更新情况，确定哪些 Actor 被触发。

| 执行轮次 | 触发 Actor | 原因                         |
| -------- | ---------- | ---------------------------- |
| 第 1 轮  | A          | 收到输入                     |
| 第 2 轮  | B、C       | A 更新了, 它们订阅的 Channel |
| 第 3 轮  | D          | B、C 完成更新                |
| 第 4 轮  | 无         | 没有新的执行任务             |

❗节点是否执行，不仅取决于图中是否存在一条边，还取决于“节点订阅的 Channel” 是否产生了有效更新。

Graph API 会将边、分支等流程关系编译成底层的调度信息。

### 4.2. Execution：执行阶段

Pregel 可以并行执行：

```bash
                   Execution 开始
                       │
           ┌───────────┴───────────┐
       Actor B                   Actor C
        执行中                     执行中
     result_b = "B"            result_c = "C"
           └──────────┬────────────┘
                      ↓
                 等待本轮执行完成
```

- ❗一个非常重要的细节：
  - 假设 B 写入了：`{"result_b": "B"}`,
  - C 在同一轮执行期间，不能直接读取 B 刚刚写入的新值。
  - 因为它们读取的是当前轮次开始时可见的 Channel 值。
  - 这避免了并行节点之间出现不确定的读写顺序。

- ❗文档中的并行执行不意味着一定使用多进程。具体执行方式取决于 Runnable、异步执行环境和运行时调度机制。

### 4.3. Update：统一更新 Channel

当 B、C 都执行完毕， Pregel 将这些更新应用到相应的 Channel。

```text
  Actor B ──> result_b Channel
  Actor C ──> result_c Channel
                   |
                   v
             Channel Update
                   |
                   v
               新的状态可见
                   |
                   v
                 下一轮
```

### 4.4. 为什么必须分成三个阶段？

假设两个 Actor 同时`直接`操作一个共享数据,可能产生竞争问题。

🔥 Plan → Execution → Update，本质上是 在控制并行计算的同步边界。

## 五、代码解读：Channel 的四种核心类型

### 5.1. LastValue：只保存最新值 【 默认 Channel 类型 】

```python
from langgraph.channels import LastValue

channel: LastValue[int] = LastValue(int)
```

❗ 如果同一轮多个 Actor 向同一个 LastValue 写入，通常不能把它当作一个自动选择最后写入者的机制。多个更新可能产生多重写入错误，应该根据实际需求选择适合的 Channel 或控制写入者数量。

### 5.2. Topic：发布订阅 和 多值收集

Topic 可以理解为一个消息主题。 多个 Actor 可以向同一个 Topic 写入消息。

| 对比     | LastValue      | Topic                |
| -------- | -------------- | -------------------- |
| 存储目标 | 最新值         | 多个值               |
| 多个写入 | 不适合直接合并 | 支持多值收集         |
| 累积     | 不累积         | 可配置               |
| 去重     | 不提供此功能   | 可配置               |
| 常见用途 | 当前状态       | 消息、事件、结果集合 |

### 5.3. BinaryOperatorAggregate：基于运算符持续聚合

```python
  import operator
  from langgraph.channels import BinaryOperatorAggregate

  total = BinaryOperatorAggregate(
      int,
      operator.add,
  )
```

它维护一个持久的聚合值。

```text
初始值：0

Actor A 写入：10
Actor B 写入：20
Actor C 写入：30

最终值：60
```

- 它与 Topic 不一样：
  - Topic 保存多条数据。
  - BinaryOperatorAggregate 保存聚合之后的结果。

### 5.4. DeltaChannel：只保存增量更新

只持久化每一步新增的写入，需要读取完整状态时再重建。

#### 5.4.1 为什么 DeltaChannel 的 Reducer 特别？

- 普通 StateGraph Reducer：通常是一次处理一个更新。
- DeltaChannel 的 Reducer：
  - 一次接收：
    - 当前状态。
    - 当前执行步骤中所有写入的集合。

    也就是 Bulk Reducer（批量 Reducer）。

  ```python
  state = ["A"]

  writes = [
      ["B"],
      ["C"],
      ["D"],
  ]

  result = my_reducer(state, writes)

  print(result)
  # ["A", "B", "C", "D"]
  ```

#### 5.4.3 为什么必须满足结合性？

文档提出：`R(R(S,[X]),[Y])=R(S,[X,Y])` 要求的是: 批次划分不应该改变最终结果。

```python
# 分两批执行
result1 = reducer(
    reducer(["A"], [["B"]]),
    [["C"]],
)

# 一次执行
result2 = reducer(
    ["A"],
    [["B"], ["C"]],
)
```

两者必须得到相同结果。

否则，LangGraph 不同的批次重建方式可能导致最终状态不同。

#### 5.4.4 Reducer 在什么时候执行？

这是 DeltaChannel 与 BinaryOperatorAggregate 最大的区别之一。

| 对比         | BinaryOperatorAggregate | DeltaChannel           |
| ------------ | ----------------------- | ---------------------- |
| 持久化内容   | 聚合后的值              | 原始增量写入           |
| Reducer 执行 | 写入更新时              | 重建状态时             |
| 读取完整状态 | 读取聚合值              | 需要重放增量           |
| 存储优化     | 取决于聚合结果大小      | 避免重复保存完整累积值 |
| 重建成本     | 较低                    | 可能需要重放历史       |

- 因此 DeltaChannel 的 Reducer 必须遵守几个原则：
  1. 必须是纯函数。
  2. 不要依赖随机数。
  3. 不要依赖当前时间。
  4. 不要通过 Reducer 修改原始写入来生成持久化数据。
  5. 需要稳定 ID 时，必须在写入 Channel 之前生成。

#### 5.4.5 snapshot_frequency：快照频率

如果完全依赖历史增量：`Step 1 -> Step 2 -> Step 3 -> ... -> Step 1000` 读取完整状态时就可能需要重放大量历史数据。

- 优化： 每隔 N 个 Pregel 执行步骤保存一次完整快照。
- 这里的取舍是：
  - 快照越频繁，存储开销越大。
  - 快照越少，重建时需要读取的增量越多。

#### 5.4.6 DeltaChannel 的版本兼容风险

这个地方在生产环境非常重要。

- 文档明确指出：
  - 从 DeltaChannel 改成普通 Channel，不建议直接用于已有线程。
  - 已经使用 DeltaChannel 的 Checkpoint，不能直接回退到不支持 DeltaChannel 的旧版本。
  - 必须提前设计迁移或数据恢复方案。

原因是两种 Channel 的 Checkpoint 编码结构不同。

这不是简单修改一个 Python 类型注解就能完成的升级。

## 六、代码解读：直接使用 Pregel 构建应用

```python
from langgraph.channels import EphemeralValue
from langgraph.pregel import Pregel, NodeBuilder

node1 = ( # 1. 创建 Actor
    NodeBuilder() # 描述与 Channel 的关系。
    .subscribe_only("a") # 1.1 订阅 Channel a
    .do(lambda x: x + x) # 1.2 执行计算逻辑
    .write_to("b") # 1.3 将结果写入 Channel b
)

app = Pregel( # 2. 创建 Pregel 实例
    nodes={ # 2.1 定义 Actor 集合
        "node1": node1,
    },
    channels={ # 2.2 定义通信通道
        "a": EphemeralValue(str),
        "b": EphemeralValue(str),
    },
    input_channels=["a"], # 2.3 指定应用入口
    output_channels=["b"], # 2.4 指定应用输出
)

result = app.invoke({"a": "foo"}) # 3. 执行应用

print(result)
# {"b": "foofoo"}
```

- ❗ EphemeralValue 是临时值 Channel，与 LastValue 不一样。它用于在运行过程中保存临时数据，不作为普通持久状态使用

```text
输入：{"a": "foo"}
      |
      v
Plan：选择 node1
      |
      v
Execution：读取 a = "foo"
      |
      v
计算："foo" + "foo"
      |
      v
Update：写入 b = "foofoo"
      |
      v
输出：{"b": "foofoo"}
```

这个例子非常简单，但已经完整展示了 Pregel 的工作方式。

## 七、StateGraph 编译后究竟发生了什么？

```python
from typing import TypedDict
from langgraph.constants import START
from langgraph.graph import StateGraph


class Essay(TypedDict):
    topic: str
    content: str | None
    score: float | None


def write_essay(essay: Essay):
    return {
        "content": f"Essay about {essay['topic']}",
    }


def score_essay(essay: Essay):
    return {
        "score": 10
    }


builder = StateGraph(Essay)

builder.add_node(write_essay)
builder.add_node(score_essay)

builder.add_edge(START, "write_essay")
builder.add_edge("write_essay", "score_essay")

graph = builder.compile()
```

- 从开发者视角：创建 StateGraph --> 添加节点 --> 添加边 --> compile() --> 获得可执行应用;
- 但从底层视角：StateGraph Builder --> 解析节点与边 --> 构建 PregelNode --> 构建 Channel --> 构建调度与路由信息 --> 创建 Pregel 实例

因此：`graph = builder.compile()` 返回的不是一个简单的 Python 函数，而是一个可以执行的 Pregel 应用实例。

### 7.1 1. graph.nodes

`print(graph.nodes)`文档展示的结构类似：

```python
{
    "__start__": PregelNode(...),
    "write_essay": PregelNode(...),
    "score_essay": PregelNode(...),
}
```

这里可以看到：Graph API 中的节点，编译后成为 PregelNode。

### 7.2. graph.channels

`print(graph.channels)`你会看到：

```python
{
    "topic": LastValue(...),
    "content": LastValue(...),
    "score": LastValue(...),

    "__start__": EphemeralValue(...),

    "write_essay": EphemeralValue(...),
    "score_essay": EphemeralValue(...),

    "start:write_essay": EphemeralValue(...),

    # 还有其他内部 Channel
}
```

注意：🔥 Graph API 中的 State 字段，并不等于 Pregel 内部的全部 Channel。

- 除了业务 State, LangGraph 还会创建内部 Channel 来管理：
  - 节点触发。
  - 节点执行结果。
  - 边和分支的调度。
  - START 入口。
  - 内部控制流。

### 7.3 Graph API 与 Pregel 的关系

| Graph API         | Pregel 底层                |
| ----------------- | -------------------------- |
| add_node()        | 创建节点执行单元           |
| add_edge()        | 构建调度和触发关系         |
| State 字段        | 映射为 Channel             |
| Annotated Reducer | 对应 Channel 更新规则      |
| compile()         | 构建可执行 Pregel 应用     |
| invoke()          | 启动 Runtime 执行          |
| 条件路由          | 转换为底层控制流与调度信息 |

注意，这是一种概念映射，不是每个 Graph API 方法都与某个 Pregel 内部对象一一对应。

## 八、能力边界：Pregel 到底负责什么？

理解底层 Runtime，最重要的是不要把所有 LangGraph 能力都归到 Pregel 身上。

| 能力            | 主要职责                                 |
| --------------- | ---------------------------------------- |
| Pregel          | 图应用执行、节点调度、Channel 更新       |
| PregelNode      | 订阅数据、执行计算、产生写入             |
| Channel         | 数据传递、状态保存与更新                 |
| StateGraph      | 声明式图构建                             |
| Functional API  | 函数式工作流构建                         |
| Checkpointer    | 保存线程执行状态与检查点                 |
| Store           | 跨线程或跨会话长期数据存储               |
| Runtime Context | 为执行提供运行时依赖和上下文             |
| Middleware      | 扩展 Agent 执行过程                      |
| FastAPI         | 对外提供 HTTP 接口、认证、权限和业务服务 |

1. Pregel 不等于 Checkpointer
   - Pregel 负责执行。
   - Checkpointer 负责持久化检查点。

2. Pregel 不等于 Store
3. Pregel 不负责你的业务权限

## 九、对比：Graph API、Functional API、Pregel 有什么区别？

| 对比     | Graph API          | Functional API             | Pregel                 |
| -------- | ------------------ | -------------------------- | ---------------------- |
| 定位     | 图结构 API         | 函数式 API                 | 底层 Runtime           |
| 核心抽象 | Node、Edge、State  | EntryPoint、Task           | Actor、Channel         |
| 流程定义 | 显式定义图         | 函数调用与任务组合         | 定义执行单元和通信机制 |
| 状态管理 | State + Reducer    | 通过任务、状态和检查点管理 | Channel                |
| 并行执行 | 支持               | 支持                       | 底层执行机制           |
| 循环执行 | 条件边、Command 等 | 函数式控制流               | 多轮调度               |
| 适用人群 | 图工作流开发者     | 函数式工作流开发者         | 框架底层开发者         |

- Graph API： 我需要一张流程图，按照节点和边执行。
- Functional API： 我需要一组函数和任务，按照函数式方式组织执行。
- Pregel： 我负责把这些流程真正运行起来。

1. 什么时候使用 Graph API？

   这种存在大量分支、并行、循环、人工审批的场景，Graph API 很直观。

2. 什么时候使用 Functional API？

   如果业务逻辑本身就是函数调用和任务组合，Functional API 可能更自然。

3. 什么时候直接使用 Pregel？

   一般业务开发不需要直接操作 Pregel。

## 十、总结：建立完整的 LangGraph Runtime 心智模型

1. 第一层：API 层: 日常开发主要使用：
   - StateGraph
   - Functional API
   - create_agent

   它们负责描述业务工作流。

2. 第二层：Runtime 层: 底层由 Pregel 执行：

   ```text
   Pregel
     |
     +-- Actor（PregelNode）
     |
     +-- Channel
     |
     +-- Plan
     |
     +-- Execution
     |
     +-- Update
   ```

   它负责把工作流真正运行起来。

3. 第三层：数据与持久化层

   ```text
      Channel
        |
        +-- LastValue
        +-- Topic
        +-- BinaryOperatorAggregate
        +-- DeltaChannel

      Checkpointer
        |
        +-- 保存执行检查点

      Store
        |
        +-- 保存跨线程长期数据
   ```

4. 最终知识地图

   <img src='./img/langGraph-8.2-LangGraph核心执行体系.png' alt='LangGraph核心执行体系' width=800 />

5. 这一篇需要记住的 8 个知识点

   | 知识点       | 核心理解                       |
   | ------------ | ------------------------------ |
   | Pregel       | LangGraph 底层执行引擎         |
   | Actor        | 负责订阅、读取和写入 Channel   |
   | Channel      | Actor 之间的数据通信与存储机制 |
   | Plan         | 决定本轮执行哪些 Actor         |
   | Execution    | 并行执行选中的 Actor           |
   | Update       | 统一应用本轮 Channel 更新      |
   | DeltaChannel | 增量持久化，读取时重建         |
   | Checkpointer | 保存执行检查点，支持恢复       |

6. 建议：

   到这里，你已经从 LangGraph 的 API 使用层进入了 Runtime 原理层。后续学习时，不必一开始就研究 Pregel 的全部内部源码，但应该理解 Actor、Channel、BSP 三者的关系。

   尤其是 DeltaChannel，它涉及长会话 Agent 的 Checkpoint 存储成本，是值得在生产架构设计时重点评估的功能。

下一步可以把这篇与前面的 Graph API、Functional API、Runtime Context、Persistence 串起来，形成一张完整的 LangGraph 从 API 到 Pregel 再到 Checkpointer 的内部执行架构图。
