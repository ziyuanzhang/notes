# langGraph-5.6-send_command(动态任务分发与控制流)

add_edge()：固定连接，按照预先定义的路径执行。
add_conditional_edges()：根据当前状态动态选择执行路径。
Send：根据运行时的数据量，动态创建多个任务并行执行。
Command：在节点内部同时完成状态更新和下一步路由。

<img src="./img/langGraph-5.6-edge的四种控制方式.png" alt="edge的四种控制方式" width=800/>

## 一、概念理解

### 1. Send 是什么？

Send 是 LangGraph 提供的一种动态任务分发机制。

它允许一个节点根据运行时的数据，向同一个目标节点发送多个不同的输入，让目标节点执行多次，并行处理这些任务。

```text
             ┌→ 分析 LangChain  ─┐
             │                  │
任务分发节点 ──┼→ 分析 LangGraph  ─┼→ 汇总节点
             │                  │
             └→ 分析 LlamaIndex  ┘
```

❗ Send 不是创建三个不同的节点，而是创建同一个节点的三个独立执行实例。

### 2. Command 是什么？

Command 是一个同时承载状态更新和控制流指令的对象。

- 一次完成两件事：
  - update：修改图状态。
  - goto：指定下一步执行哪个节点。

- 可以理解为：Command = State Update + Routing。

它让节点本身拥有主动控制后续执行路径的能力。

❗注意：Command 并不意味着必须替代条件边。文档明确建议：如果只需要路由，优先使用 add_conditional_edges()。

### Send vs Command 区别

Send 关注的是：把任务拆开，分发给谁，以及每个任务携带什么输入。

Command 关注的是：当前节点执行完之后，如何更新状态，以及接下来执行谁。

## 二、为什么需要 Send 和 Command？

1. 普通条件边无法很好地表达动态任务数量
2. 普通条件边无法在节点返回值中直接携带状态更新

## 三、层级关系

<img src="./img/langGraph-5.6-api层级关系.png" alt="api层级关系" width=800>

❗Send 和 Command 并不是独立于 Graph API 的另外一套工作流系统。

- 它们是 Graph API 的运行时控制机制。
  - Send 依赖 StateGraph 定义的目标节点。
  - Command 依赖 StateGraph 定义的节点和状态结构。
  - 两者都由 LangGraph 的图执行引擎调度。

## 四、工作原理

### 4.1. Send 的工作原理

```python
def continue_to_jokes(state: OverallState):
    return [
        Send(
            "generate_joke", # 	目标节点名称
            {"subject": s} # 	该节点本次执行接收的输入(❗第二个参数不是完整的 OverallState，而是该 Worker 本次调用需要的输入)
        )
        for s in state["subjects"]
    ]
```

图的整体状态结构与某个 Worker 的局部输入结构可以不同。

- 经典的 Map-Reduce 模式：

| 阶段   | LangGraph 实现       |
| ------ | -------------------- |
| Map    | Send 分发任务        |
| Worker | 目标节点多次执行     |
| Reduce | Reducer 合并状态     |
| 汇总   | 后续节点处理聚合结果 |

补充：Reducer 负责合并状态更新, 不负责质量评估。

### 4.2. Command 的工作原理

```python
def node_a(state: State) -> Command[Literal["node_b", "node_c"]]:
    value = random.choice(["b", "c"])
    goto = "node_b" if value == "b" else "node_c"
    return Command(
        update={"foo": value},
        goto=goto,
    )
```

- Command 的三个核心字段

  | 字段   | 作用                     |
  | ------ | ------------------------ |
  | update | 更新当前图的 State       |
  | goto   | 指定下一步执行的节点     |
  | graph  | 指定控制流发生在哪一层图 |

#### 4.2.1 为什么要使用 Literal？

`Command[Literal["node_b", "node_c"]]` 这里的 Literal 声明了可能的目标节点。

- 它的作用包括：
  1. 明确声明节点可能跳转到哪些位置。
  2. 为静态类型检查提供信息。
  3. 让 graph.get_graph() 能够正确绘制 Command 的跳转关系。

注意，这不是运行时路由的唯一依据。真正的运行时选择仍然由 goto 决定。

**一个重要区别：Command 不需要配置条件边**

### 3. Command.PARENT：子图如何跳转到父图？

```text
Parent Graph
│
├── subgraph
│   └── node_a
│
├── node_b
│
└── node_c
```

- 普通：`return Command(goto="node_b")` 默认是在当前图的作用域中寻找目标节点。
- 如果要跳转到父图，则使用：

  ```python
  return Command(
      update={"foo": "bar"},
      goto="node_b",
      graph=Command.PARENT,
  )
  ```

  Command.PARENT 的含义：告诉 LangGraph：这次 Command 的路由目标属于当前子图的直接父图。

* 为什么父子图都需要 Reducer？
  当子图和父图有同名 State Key，并且子图通过 Command.PARENT 更新这个 Key 时，父图需要定义对应的 Reducer。

### 4. Command 在 Tool 中的使用

```python
@tool
def lookup_user_info(runtime: ToolRuntime):
    user = runtime.server_info.user if runtime.server_info else None

    user_info = get_user_info(
        user.identity if user is not None else None
    )

    return Command(
        update={
            "user_info": user_info,
            "messages": [
                ToolMessage( # 用于关联当前 Tool Call 和工具执行结果。
                    "Successfully looked up user information",
                    tool_call_id=runtime.tool_call_id,
                )
            ],
        }
    )
```

- 第一：Tool 可以直接更新图状态。
- 第二：为什么要返回 ToolMessage？
  因为 LangChain 的消息协议要求：当 AIMessage 发起 Tool Call 后，需要有对应的 ToolMessage 返回工具执行结果。

优先使用预构建的 ToolNode 处理返回 Command 的 Tool，因为它能够将 Command 正确传播到图状态。如果自己实现 Tool Calling Node，则需要自行处理和传播 Tool 返回的 Command。

### 5. Command 与 Interrupt 的关系

| 使用场景          | Command 用法                         |
| ----------------- | ------------------------------------ |
| 节点内部路由      | return Command(update=..., goto=...) |
| Tool 更新状态     | return Command(update=...)           |
| 从 Interrupt 恢复 | graph.invoke(Command(resume=...))    |

## 五、代码解读：把 Send 和 Command 放在一起理解

Send 负责横向扩展任务，Command 负责纵向控制流程。

## 六、能力边界

所以设计时应该明确：

- 只需要路由：优先条件边。
- 需要状态更新 + 路由：使用 Command。
- 需要动态创建多个执行实例：使用 Send。

不要为了追求统一而把所有控制流都写成 Command。

## 七、对比：Send、Command、Conditional Edges

| 机制                  | 决策位置       | 任务数量       | 是否修改 State     | 典型用途       |
| --------------------- | -------------- | -------------- | ------------------ | -------------- |
| add_edge              | 图定义时       | 固定           | 否                 | 顺序执行       |
| add_conditional_edges | 路由函数       | 通常选择路径   | 否（路由函数本身） | 条件分支       |
| Send                  | 路由函数运行时 | 动态多个       | 通过 Worker 返回值 | 并行任务       |
| Command               | 节点内部       | 一个或多个目标 | 可以               | 状态更新和路由 |

## 八、总结

### 1. 最终建立的知识体系

LangGraph Graph API 控制流体系

1. 固定控制流
   - add_edge()：固定执行路径

2. 条件控制流
   - add_conditional_edges()：条件路由

3. 动态任务控制
   - Send：动态任务分发
   - Reducer：并发状态合并

4. 节点级控制
   - Command(update=...)：更新状态
   - Command(goto=...)：动态跳转
   - Command.PARENT：跳转父图

5. 执行暂停与恢复
   - interrupt()：暂停
   - Command(resume=...)：恢复

### 2. 用一句话记住

| 机制              | 记忆方式                 |
| ----------------- | ------------------------ |
| Edge              | 按照固定路线走           |
| Conditional Edges | 判断走哪条路线           |
| Send              | 一个任务拆成多个并行任务 |
| Reducer           | 合并多个任务的结果       |
| Command           | 更新状态的同时决定下一步 |
| Command.PARENT    | 从子图跳回父图           |
| Interrupt         | 暂停等待外部输入         |

### 本篇核心结论：

Send 解决动态并行，Command 解决节点级控制，Conditional Edges 解决条件路由。三者共同构成 Graph API 的动态控制流体系。
