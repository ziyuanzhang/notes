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
