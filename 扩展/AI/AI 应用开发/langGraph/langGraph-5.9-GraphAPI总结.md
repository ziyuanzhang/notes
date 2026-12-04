# langGraph-5.9-GraphAPI总结

```text
Thinking in the Graph API → 培养架构设计能力（怎么想）
    ↓
Build checklist for the Graph API → 形成技术实现能力（怎么做）
    ↓
Graph API Overview → 理解底层机制（为什么这样）
    ↓
State / Edge / Send·Command / 节点配置 / 可视化 → 专项深入
```

| 文档                      | 核心问题                 | 学习目标     |
| ------------------------- | ------------------------ | ------------ |
| Thinking in the Graph API | 应该如何思考和设计图？   | 建立设计思维 |
| Build checklist           | 实际构建图时做哪些决策？ | 掌握构建步骤 |
| Graph API overview        | 有哪些组件、如何执行？   | 理解底层机制 |

❗一句话定位：

- Graph API 不是 Agent 专用 API，而是通用的状态化工作流编排框架；
- LangGraph 的核心价值不是让大模型更聪明，而是让 Agent 执行过程可编排、可控制、可恢复。

## 一、设计思维（Thinking in the Graph API）

### 1.1 核心思想

先设计业务流程 → 再设计状态结构 → 然后实现节点 → 最后连接并编译图。

Graph = State（数据在哪）+ Node（做什么）+ Edge（下一步去哪）

### 1.2 为什么需要 Graph API

| 对比     | 普通 Python   | LangGraph          |
| -------- | ------------- | ------------------ |
| 流程控制 | if/else、循环 | Edge、Command      |
| 数据传递 | 参数、返回值  | Shared State       |
| 执行边界 | 自己划分      | Node               |
| 检查点   | 自己实现      | Checkpointer       |
| 暂停恢复 | 自己实现      | interrupt / resume |
| 节点重试 | 自己实现      | RetryPolicy        |
| 适用场景 | 简单逻辑      | 复杂有状态工作流   |

不是 Python 做不到，而是需要自行开发和维护。

### 1.3 Node 的四种业务职责（非 LangGraph 类型）

1. LLM steps：理解、分析、生成、推理
2. Data steps：获取外部信息
3. Action steps：执行外部操作
4. User input steps：获取人工输入

### 1.4 节点粒度权衡（重要）

- 节点越小 → 检查点越频繁 → 故障恢复重做越少 → 测试调试更容易，但图的复杂度上升

- 节点合并 → 失去独立检查点 → 失败时可能重复执行 → 无法单独检查中间结果

> 拆分依据：**业务职责、失败边界、重试需求、调试需求**。不是越细越好。

### 1.5 缓存边界

搜索结果缓存属于**应用层实现**，LangGraph 不自动缓存外部 API 结果；拆更多 Node 不会自动带来缓存收益。

---

## 二、 构建步骤（Build checklist，五层模型）

① 数据层 State → ② 流程层 Control Flow → ③ 动态控制层 Send/Command→ ④ 运行保障层 Runtime → ⑤ 验证层 Visualization

### Step 1：Define shared state（数据层）

**作用**：Node 之间不直接调用、不传函数参数，通过 State 读写，LangGraph 按字段 Reducer 合并更新。

#### 2.1.1 **定义方式**：

| 方式               | 作用       | 特点                                           |
| ------------------ | ---------- | ---------------------------------------------- |
| TypedDict          | 定义 State | 轻量类型标注，无运行时校验，**大多数场景推荐** |
| dataclass          | 定义 State | Python 数据类，低开销                          |
| Pydantic BaseModel | 定义 State | 支持运行时校验（受限），开销较高               |
| StateSchema        | 定义 State | **TypeScript** 的状态 Schema ❗                |

- **Reducer**：决定同字段多次更新如何合并。
  1.  无 Reducer → 默认覆盖；
  2.  有 Reducer → 按规则合并（如 `Annotated[list, operator.add]`、`add_messages`）。

> ⚠️ Reducer 不是锁，不控制执行顺序，只负责合并；**并行更新的合并顺序不应被当作业务排序保证**。

#### 2.1.2 **Schema 边界**：

| 概念          | 解决的问题                                 |
| ------------- | ------------------------------------------ |
| Input Schema  | 外部允许传入什么                           |
| Overall State | 图内部共享什么                             |
| Output Schema | 最终返回什么（输出过滤，不改变内部 State） |
| Private State | 节点间中间数据组织（**不等于数据保密**）   |

### Step 2：Choose control flow（流程层）

| 流程     | 解决的问题     | 主要 API                        |
| -------- | -------------- | ------------------------------- |
| Sequence | 固定顺序       | `add_edge()` / `add_sequence()` |
| Branch   | 条件选择路径   | `add_conditional_edges()`       |
| Parallel | 同时执行多分支 | 多条边 / Fan-out                |
| Loop     | 重复直到结束   | 回边 + 条件边                   |

### Step 3：Send / Command（动态控制层）

- **Send**：运行时动态创建 N 个相同 Worker 的执行实例，每个携带不同输入（Map-Reduce / Orchestrator-Worker）
- **Command**：节点返回时组合 `update`（改 State）+ `goto`（路由）

### Step 4：Configure nodes（运行保障层）

Retry / Timeout / Error Handler / Cache / Runtime Context / Config

### Step 5：Visualize（验证层）

`get_graph().draw_mermaid()` / `draw_mermaid_png()` / `draw_png()`

---

## 三、 核心机制（Graph API Overview）

### 3.1 三层架构

```text
第一层 图结构：State / Node / Edge
第二层 流程控制：Conditional Edge / Send / Command
第三层 执行基础设施：Super-step / Checkpoint / Runtime
```

### 3.2 Graph 生命周期

定义 State → 定义 Node → 定义 Edge → compile() → invoke()/stream() → Checkpoint

`StateGraph` 是构建器，`compile()` 后的 graph 才可执行。

### 3.3 Super-step（执行调度单位，关键概念）

基于 Pregel 思想：

1. 同一 Super-step 中多个节点**并行**执行
2. 串行节点属于不同 Super-step
3. 无待处理消息、所有节点不活跃时图结束
4. **Super-step 边界 = Checkpoint 边界 = 故障恢复边界**

> ⚠️ 同一 Super-step 中的并行节点**读不到彼此尚未合并的更新**；它们读取的是同一轮开始时的 State。

### 3.4 Node 输入不止 State

```python
def node(state: State, config: RunnableConfig, runtime: Runtime[Context]):
    ...
```

- state：当前图状态
- config：RunnableConfig（thread_id、tags、recursion_limit…）
- runtime：运行时对象（context、store、stream_writer、execution_info…）

### 3.5 幂等性（必须建立的认识）

Resume 时**节点函数从头重新执行**，不是从 interrupt() 下一行继续。因此：

- 有副作用的操作放在中断之后，或
- 执行前检查是否已执行，或
- 用业务唯一键实现幂等（幂等键 + 结果缓存 / Upsert / 写入前检查）
- 将独立恢复需求封装为 **Task**（Task 保存已完成结果，可复用）

| 执行单元   | Checkpoint 特性         | 恢复行为           |
| ---------- | ----------------------- | ------------------ |
| 普通函数   | 不独立产生              | 随所在 Node 重执行 |
| Task       | 保存已完成任务结果      | 已完成 Task 可复用 |
| Subgraph   | 可拥有自己的 Checkpoint | 子图内部恢复       |
| Graph Node | Super-step 后保存       | 从对应恢复边界继续 |

---

## 四、State 专项（5.4）

### 4.1 更新机制

节点返回**更新字典**，不直接修改 State；LangGraph 按 Reducer 合并。

| 机制      | 行为                   | 例子                 |
| --------- | ---------------------- | -------------------- |
| 默认更新  | 覆盖旧值               | answer = "新答案"    |
| Reducer   | 按规则合并             | messages = old + new |
| Overwrite | 跳过 Reducer，强制替换 | Overwrite([]) 清空   |

> ⚠️ **Overwrite 限制**：
>
> - 同一 Super-step 中同一字段只允许一个节点使用 Overwrite；
> - 多个节点同时 Overwrite 会触发 InvalidUpdateError；
> - Overwrite 会丢弃该轮其他节点对该字段的普通更新。
> - 不要当普通更新用。

### 4.2 add_messages vs operator.add

- `MessagesState` 自带 `messages: Annotated[list[AnyMessage], add_messages]`。
- `add_messages`支持按 message ID 更新已有消息、反序列化常见消息格式，比 `operator.add` 更适用 Human-in-the-loop 修改消息的场景。

### 4.3 Pydantic 三个限制

1. Graph 输出不是 Pydantic 模型实例
2. 运行时校验只发生在**第一个节点输入处**，后续节点和输出不自动校验
3. 递归校验可能影响性能

### 4.4 Private State 的 Streaming 陷阱

`stream_mode="values"` 默认输出完整 State Channels，**Private State** 可能被暴露【它不是安全隔离】。

只想看每节点增量用 stream_mode="updates"。

## 五、Edge / 控制流专项（5.5）

### 5.1 四种控制流 API

| 控制流 | API                     | 作用         |
| ------ | ----------------------- | ------------ |
| 顺序   | add_edge()              | 固定先后     |
| 并行   | 多条 add_edge()         | 并发调度     |
| 条件   | add_conditional_edges() | 运行时选目标 |
| 循环   | Edge + 条件边           | 重复直到退出 |

它们是**Edge 的组合模式**，不是四种图类型。

### 5.2 汇聚三种方式（易混重点）

| 机制                       | 等待条件                       | 适用场景                     |
| -------------------------- | ------------------------------ | ---------------------------- |
| 独立 Edge（b→d、c→d）      | 任一上游完成即触发             | 分支独立触发，D 可能执行多次 |
| 列表 Edge（["b","c"] → d） | 所列节点全部完成               | 固定分支汇聚，D 只执行一次   |
| defer=True                 | **图中其他待执行任务全部完成** | 分支长度不一致、动态分支     |

> ⚠️ 1. defer=True 不是只等直接上游； 2. 用 Send 直接发给 D 仍可单独触发 D。

### 5.3 循环保护双机制

| 对比           | RemainingSteps(主动) | GraphRecursionError  |
| -------------- | -------------------- | -------------------- |
| 检测时机       | 达到限制之前         | 达到限制之后         |
| 处理位置       | 图内部（条件路由）   | 图外部（try/except） |
| 能否走备用路径 | 可以（优雅降级）     | 当前运行已异常停止   |
| 适用场景       | Agent 优雅收尾       | 最终安全兜底         |

> recursion_limit 限制的是 **Super-step 数量**，不是 Python 函数递归深度，也不是某 Node 调用次数。生产级 Agent 两种机制都应考虑。

### 5.4 常见误区表（原文精华）

| 误区                           | 正确理解                               |
| ------------------------------ | -------------------------------------- |
| add_sequence() 是新机制        | 只是顺序 Edge 的快捷写法               |
| 多条 Edge 一定等所有节点       | 不一定，列表 Edge 才表达全体汇聚       |
| 并行节点能读彼此实时 State     | 同一 Super-step 中看不到对方未合并更新 |
| Reducer 保证并行更新顺序       | 不保证                                 |
| defer=True 只等直接上游        | 等图中其他待执行任务完成               |
| 条件边只能返回一个节点         | 可以返回多个                           |
| Send 和条件边一样              | Send 为每个任务提供独立输入            |
| Command 完全替代条件边         | 职责不同，可共存                       |
| recursion_limit 是函数递归深度 | 限制 Super-step                        |
| RemainingSteps 是普通业务字段  | 框架提供的 Managed Value               |
| Async 代表自动并行             | 不代表，需结合调度与真正异步 I/O       |

---

## 六、Send / Command 专项（5.6）

### 6.1 职责对照（核心表）

| 机制                  | 决策位置       | 任务数量       | 是否修改 State     | 典型用途        |
| --------------------- | -------------- | -------------- | ------------------ | --------------- |
| add_edge              | 图定义时       | 固定           | 否                 | 顺序执行        |
| add_conditional_edges | 路由函数       | 通常选择路径   | 否（路由函数本身） | 条件分支        |
| Send                  | 路由函数运行时 | 动态多个       | 通过 Worker 返回值 | 并行任务        |
| Command               | 节点内部       | 一个或多个目标 | 可以               | 状态更新 + 路由 |

### 6.2 Send 要点

`return [Send("worker", {"document": doc}) for doc in state["documents"]]`

- **不是**创建多个节点，而是同一节点多个**执行实例**;
- 第二个参数是 Worker **本次调用的局部输入**，不必等于 OverallState（Worker 输入可用局部 Schema，但返回值仍需符合图的状态更新机制）
- 多个 Worker 写同一字段 → 必须合理定义 Reducer

### 6.3 Command 要点

| 字段   | 作用                                  |
| ------ | ------------------------------------- |
| update | 更新 State                            |
| goto   | 指定下一步节点                        |
| graph  | Command.PARENT 表示路由目标在直接父图 |

- `Command[Literal["a","b"]`]` 的 Literal 是**类型标注**，用于静态检查和 get_graph() 绘图，**不是运行时路由依据**;
- `Command.PARENT`：子图跳父图；父子图有同名 Key 且子图更新时，**父图需定义对应 Reducer**;
- Tool 返回 Command 时：必须返回 `ToolMessage`（含 `tool_call_id`），优先用 `ToolNode` 自动传播；自定义 Tool Calling Node 需自行传播 Command

### 6.4 ⚠️ 最重要的注意事项

**不要在同一个 Node 上同时使用静态边和动态路由**。 `Command(goto="c")`不会取消已配置的`add_edge("a","b")`，可能导致 b 和 c 都被执行（除非你确实希望两条路径都生效）。

### 6.5 选择决策树

- 只需要固定顺序？ → add_edge
- 只需要按状态选路径？ → add_conditional_edges
- 需要运行时动态创建多个相同 Worker 且输入不同？ → Send
- 需要在节点内同时更新 State 和决定下一步 / 恢复 Interrupt / 工具内路由？ → Command

---

## 七、 节点配置专项（5.7）

### 7.1 先区分四个概念（核心）

| 对比              | State                | Context                    | Runtime                              | Config                                            |
| ----------------- | -------------------- | -------------------------- | ------------------------------------ | ------------------------------------------------- |
| 核心职责          | 业务状态             | 运行上下文                 | 运行时能力入口                       | Runnable 执行配置                                 |
| 来源              | 工作流输入及节点更新 | 调用方                     | LangGraph 运行环境                   | invoke 时传入                                     |
| 是否动态更新      | 是                   | 通常不更新                 | 由运行环境管理                       | 每次运行固定                                      |
| Checkpoint 持久化 | 可以                 | 不自动持久化               | 不作为 State 持久化                  | 视配置而定                                        |
| 典型内容          | 问题、答案、检索结果 | 用户、租户、权限、模型选择 | Store、stream_writer、execution_info | thread_id、tags、recursion_limit、max_concurrency |

> State 记录发生了什么；Context 告诉本次运行用什么配置；Runtime 是节点访问运行时能力的入口；  
> Config 控制一次 Runnable 执行的配置。

### 7.2 能力清单

| 能力       | API                                                                   | 关键边界                                                                                                                                                  |
| ---------- | --------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 运行时配置 | context_schema + runtime.context                                      | TypedDict 不等于运行时完整校验                                                                                                                            |
| 重试       | RetryPolicy(max_attempts, retry_on)                                   | 默认策略排除 ValueError/TypeError 等，HTTP 只重试 5xx；重试 = 重执行同一 Node，不是整个 Graph；**重试≠幂**等                                              |
| 超时       | timeout=秒/timedelta/TimeoutPolicy(run_timeout, idle_timeout)         | **只适用于异步节点**，同步节点设置会在编译时失败；异常是 `NodeTimeoutError`；每次重试重新计时；超时尝试不提交缓冲的 State 更新；**超时≠底层外部操作停止** |
| 错误处理   | error_handler(state, error: NodeError) -> Command                     | 重试耗尽后执行，可用 Command 更新状态并跳转恢复分支                                                                                                       |
| 全局默认   | set_node_defaults()                                                   | 优先级：节点级 > Graph 级；`retry_policy`/`timeout` 也应用于 Error Handler，`cache_policy/error_handler` 仅普通节点；不自动继承到子图                     |
| 执行信息   | runtime.execution_info                                                | thread_id（会话）→ run_id（单次运行）→ task_id（单节点单次执行）；`node_attempt` 可影响业务决策（如切换备用 API）                                         |
| 服务信息   | runtime.server_info                                                   | 与 **LangSmith Agent Server 强绑定**，本地通常为 None                                                                                                     |
| 优雅关闭   | RunControl + request_drain() + runtime.drain_requested + GraphDrained | SIGTERM → request_drain → Super-step 边界检查 → 写 Checkpoint → 抛 GraphDrained；`不是立即杀死函数，也不是自动完成所有工作 `                              |
| 节点缓存   | CachePolicy(ttl, key_func) + compile(cache=InMemoryCache())           | 两步缺一不可；默认 key 是输入 pickle 哈希；ttl 单位秒；**InMemoryCache 是进程内缓存，不是分布式缓存**；多租户需隔离缓存                                   |

### 7.3 生产级节点示例

```python
builder.add_node(
    "retrieve",
    retrieve_node,
    retry_policy=RetryPolicy(max_attempts=3),
    timeout=TimeoutPolicy(run_timeout=10),
    error_handler=retrieve_error_handler,
    cache_policy=CachePolicy(ttl=60),
)
builder.add_node("fallback", fallback_node)
builder.add_edge(START, "retrieve")
builder.add_edge("retrieve", END)
builder.add_edge("fallback", END)
graph = builder.compile(cache=InMemoryCache())
```

### 7.4 invoke 签名（5.7.1）

`graph.invoke(input, config=None, *, context=None, ...)`

| 参数    | 作用           | 对应概念                       |
| ------- | -------------- | ------------------------------ |
| input   | Graph 初始输入 | State                          |
| config  | RunnableConfig | Config                         |
| context | 本次运行上下文 | Context（\* 后必须关键字传入） |

RunnableConfig 常见项：configurable（如 thread_id）、tags、metadata、recursion_limit、callbacks、run_name、max_concurrency。

## 八、图可视化（5.8）

### 8.1 定位

`get_graph()`、`draw_mermaid()`、`draw_mermaid_png()`、`draw_png()` 只**读取 Graph 结构描述做静态可视化**，不执行、不调度。

> Graph Visualization ≠ 运行时执行轨迹可视化；Visualization ≠ Observability。

### 8.2 三种方式

| 方式               | 说明                                                    |
| ------------------ | ------------------------------------------------------- |
| draw_mermaid()     | 输出 Mermaid 文本（默认；注意发送给外部服务的隐私风险） |
| draw_mermaid_png() | 基于 Mermaid 渲染 PNG，可切 Pyppeteer 本地渲染          |
| draw_png()         | 基于 Graphviz，需安装系统级 Graphviz 二进制             |

### 8.3 易混点

`add_conditional_edges("node1", router) `中的 `router` **不是 Graph Node**，是条件路由函数，不会产生名为 router 的节点。

---

## 九、能力边界（LangGraph 负责 vs 不负责）

| 能力              | 是否负责  | 说明                                                                    |
| ----------------- | --------- | ----------------------------------------------------------------------- |
| 节点调度          | ✅        | 按 Graph 结构调度                                                       |
| 状态管理          | ✅        | State + Reducer                                                         |
| 条件路由          | ✅        | Conditional Edges                                                       |
| 动态任务分发      | ✅        | Send                                                                    |
| 状态更新+跳转组合 | ✅        | Command                                                                 |
| 持久化执行状态    | ✅        | Checkpointer                                                            |
| 跨会话长期存储    | ✅        | Store                                                                   |
| 节点容错          | ✅        | Retry / Timeout / Error Handler                                         |
| 数据库业务事务    | ❌        | 需应用自行设计                                                          |
| 分布式任务队列    | ❌ 不等同 | **Graph 调度 ≠ Celery 式分布式调度**（Send 不提供跨机器租约、消息重投） |
| RBAC / 多租户权限 | ❌        | 业务层实现                                                              |
| 完整可观测平台    | ❌        | 需日志、Tracing、指标配套                                               |

- 三个必须区分的概念：
  1. Graph 调度 ≠ 分布式任务调度
  2. Checkpointer ≠ 业务数据库事务（不保证扣款、外部 API、Graph State 三者原子性）
  3. Visualization ≠ Observability

### 9.1 自主可控技术栈建议

| 层级       | 技术选择                                |
| ---------- | --------------------------------------- |
| API 层     | FastAPI                                 |
| Agent 编排 | LangGraph                               |
| 模型层     | LangChain Model / OpenAI-compatible API |
| 持久化     | PostgreSQL Checkpointer                 |
| 缓存       | Redis                                   |
| 业务数据库 | PostgreSQL + SQLAlchemy                 |
| 权限       | FastAPI RBAC / 租户隔离                 |
| 观测       | OpenTelemetry + Grafana                 |
| 审计       | 自建审计表                              |

> LangGraph 只是工作流引擎，不是整个系统的中心依赖。

### 9.2 LangGraph 能力三分类（自主可控视角）

- 本地核心能力：Runtime Context、Retry、Timeout、Error Handler、Node Defaults、Execution Info、Node Cache、Drain API —— 无需 Agent Server

- 可替换基础设施：InMemoryCache、SqliteCache、自定义缓存、日志/审计系统

- 平台绑定能力：runtime.server_info、assistant_id、graph_id、Agent Server 认证用户 —— 依赖 LangSmith Agent Server

## 十、总结

### 10.1 知识地图

```text
LangGraph Graph API
│
├── State：管理数据（Schema / Reducer / Overwrite / Input-Output-Private）
├── Node：执行任务（State + Config + Runtime 注入）
└── Edge：控制执行
    ├── add_edge        → Sequence / Parallel / Fan-in
    ├── add_conditional_edges → 条件路由 / 动态分支 / 循环终止
    ├── Send            → 动态 Fan-out（Map-Reduce）
    └── Command         → State Update + Routing / resume / PARENT

执行基础设施
├── Super-step（调度单位 + Checkpoint 边界）
├── Checkpoint / Interrupt / Resume / Task（幂等性）
├── Runtime Context / Config / Store
└── 执行保护：defer / recursion_limit / RemainingSteps / GraphRecursionError

节点配置
├── RetryPolicy / TimeoutPolicy / error_handler / set_node_defaults
├── execution_info / server_info / drain_requested
└── CachePolicy + Cache（InMemoryCache 等）

可视化
└── get_graph().draw_mermaid() / draw_mermaid_png() / draw_png()
```

### 10.2 最终记忆口诀

State 管数据，Node 干活，Edge 控流程；Conditional 做判断，Send 做分发，Command 管更新和跳转；Super-step 管调度，Checkpoint 管恢复。

### 10.3 必须建立的八个认知

- Graph API 首先是一种工作流设计思想，不只是 API 集合
- State 是共享数据，不是节点执行流程
- Node 是普通业务函数，读 State 返回更新
- Edge 负责固定连接，Command 负责动态路由
- Node 边界是重要的检查点、故障恢复、重试边界
- interrupt 负责暂停，Checkpointer 支持保存恢复
- Resume 时节点从头重新执行，必须考虑幂等性
