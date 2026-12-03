## langGraph-5.7.1-invoke配置

- Config 通常指 RunnableConfig，常见配置：
  RunnableConfig 属于 LangChain Core 的 Runnable 体系，直接复用了 LangChain Core 的配置机制。

  | 配置            | 作用                           |
  | --------------- | ------------------------------ |
  | configurable    | 传递可配置参数，例如 thread_id |
  | tags            | 执行标签                       |
  | metadata        | 执行元数据                     |
  | recursion_limit | 限制递归执行深度               |
  | callbacks       | 回调处理                       |
  | run_name        | 本次运行名称                   |
  | max_concurrency | 并发控制                       |

  它主要控制的是一次 Runnable / Graph 执行。

- Python API 的核心签名可以理解为：

```python
graph.invoke(
    input,
    config=None,
    *,
    context=None,
    ...
)
```

| 参数    | 作用              | 对应概念 |
| ------- | ----------------- | -------- |
| input   | Graph 初始输入    | State    |
| config  | Runnable 执行配置 | Config   |
| context | 本次运行上下文    | Context  |

其中 `*` 很重要：它表示后面的 context 必须通过关键字传入。

- graph.invoke() 有多个参数，其中 State、Config、Context 是我们当前最需要理解的三个。
  1. 第一个 {} ：作为 Graph 的初始输入状态。
     - Graph 的输入 Schema 允许空输入，或者有其他机制能补足所需数据。如果节点必须读取 question，空字典就可能导致错误。

## 为什么 context 和 config 要分开？因为它们解决的问题不同。

context： 于业务运行上下文。
config：属于 Graph 执行配置。

```python
def my_node(state: State, config: RunnableConfig, runtime: Runtime[Context]):

    # 业务状态
    question = state["question"]

    # Runnable 执行配置
    thread_id = config["configurable"]["thread_id"]

    # 运行上下文
    user_id = runtime.context.user_id

    return {
        "answer": f"{question}, user={user_id}"
    }
```

### Configure nodes 与 Fault tolerance

Configure nodes 是节点配置的总入口，Fault tolerance 是其中关于可靠性和异常恢复的重要专题。

- Configure nodes（节点配置）: 告诉 LangGraph 节点应该如何运行
  1. Runtime configuration: 运行时传入模型、提示词等配置。

  2. RetryPolicy: 节点失败后是否重试。

  3. Timeout: 节点执行多久算超时。

  4. Error Handler: 节点失败后如何恢复。

  5. Node Defaults: 如何统一设置节点默认策略。

  6. Cache Policy: 如何缓存节点执行结果。

- Fault tolerance（故障容错）

重点深入研究 RetryPolicy、Timeout、Error Handler 如何配合，以及失败后的恢复机制。

## 当前 Graph API 学习体系中的位置

| 学习模块          | 主要内容                             | 解决的问题           |
| ----------------- | ------------------------------------ | -------------------- |
| State             | Schema、Reducer、Input/Output        | 数据怎么流转         |
| Context / Runtime | Context、Runtime、Store              | 节点如何获得外部依赖 |
| Config            | RunnableConfig                       | 一次运行如何配置     |
| Configure nodes   | Retry、Timeout、Error Handler、Cache | 节点如何配置         |
| Fault tolerance   | 重试、超时、异常恢复                 | 节点失败怎么办       |
| Persistence       | Checkpointer、Checkpoint             | 如何保存和恢复执行   |
| Control flow      | Edge、Command、Send                  | 下一步执行什么       |
