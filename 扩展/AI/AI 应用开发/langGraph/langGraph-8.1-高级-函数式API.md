# langGraph-8.1-高级-函数式API

如果已经有一套完整的 Agent 或 Python 工作流，不想重写成 LangGraph 的 StateGraph，能不能直接获得 LangGraph 的持久化、断点恢复、人工介入、并发执行和流式输出能力？ 答案是可以，这就是 Functional API 的定位。

Graph API 是用图结构组织工作流；Functional API 是用普通 Python 函数组织工作流，再由 LangGraph 为函数补充运行时能力。

- 新建 LangGraph Agent / Workflow：优先使用 Graph API。
- 已有其他框架的 Agent，需要接入 LangSmith Agent Server：考虑 Functional API。

## 一、概念理解

### 1.1 Functional API（函数式 API）是 LangGraph 提供的一种工作流构建方式。

允许继续使用普通 Python 代码：

- 函数调用
- if / else
- for / while
- 普通变量
- 函数返回值

只需要在关键函数上增加两个装饰器：

| 装饰器      | 作用                                       |
| ----------- | ------------------------------------------ |
| @entrypoint | 声明工作流入口，管理执行、持久化和中断     |
| @task       | 声明独立任务，管理任务结果保存、并发和恢复 |

<img src='./img//langGraph-8.1-FunctionalAP的核心结构.png' alt ='FunctionalAP的核心结构' width=800 />

### 1.2. 它和普通 Python 函数有什么区别？

```python

from langgraph.func import entrypoint

@entrypoint # 普通函数添加装饰器，就变成一个 LangGraph 工作流对象
def workflow(name: str):
    return f"Hello, {name}"

# ===============================
workflow.invoke("Alice")
workflow.ainvoke("Alice")
```

❗注意：文档中的 @entrypoint 装饰器会产生一个 Pregel 实例，而不是简单地返回原始 Python 函数。

Pregel：底层

## 二、为什么需要 Functional API？

### 2.1 减少改造成本

```python
def agent(question: str):
    context = retrieve(question)

    answer = call_llm(
        question=question,
        context=context
    )

    return answer
# == 改造 =============================
from langgraph.func import entrypoint, task

@task
def retrieve_task(question: str):
    return retrieve(question)

@task
def llm_task(question: str, context: str):
    return call_llm(question, context)

@entrypoint
def agent(question: str):
    context = retrieve_task(question).result()
    answer = llm_task(question, context).result()

    return answer
```

### 2.2 核心价值

| 需求                 | Functional API 提供的能力 |
| -------------------- | ------------------------- |
| 保留原有 Python 代码 | 普通控制流                |
| 长期保存工作流状态   | Checkpointer              |
| 中断后继续执行       | Interrupt / Resume        |
| 不重复执行已完成任务 | Task Result 恢复          |
| 独立任务并发         | Future-like Task          |
| 自定义流式输出       | StreamWriter              |
| 长期记忆             | Store                     |
| 任务级重试           | Retry Policy              |

Functional API 并不是让 Python 函数自动拥有所有这些能力。

持久化需要 Checkpointer；任务恢复需要合理使用 @task；长期记忆需要 Store；人工审核需要 Interrupt。

## 三、层级关系

Functional API 可以分为四个层次。

1. 业务代码层：Python 函数、if/else、循环、业务逻辑

2. 工作流定义层：@entrypoint、@task

3. 执行管理层：Pregel、Future、Checkpoint、Interrupt、Resume

4. 基础设施层：Checkpointer、Store、Serializer、LangSmith 等

- 特别注意：
  - Checkpointer 负责短期、线程级的执行状态持久化。
  - Store 负责跨线程的长期记忆。
  - Task 负责离散工作单元及其结果恢复。
  - Entrypoint 负责工作流级别的执行与中断管理。

## 四、工作原理

### 4.1. Entrypoint：工作流入口

@entrypoint 是整个工作流的管理入口。

```python
from langgraph.checkpoint.memory import InMemorySaver
from langgraph.func import entrypoint

checkpointer = InMemorySaver()

@entrypoint(checkpointer=checkpointer)
def my_workflow(name: str) -> str:
    return f"Hello, {name}"

config = {
    "configurable": {
        "thread_id": "1"
    }
}

result = my_workflow.invoke("Alice", config)

print(result)
```

#### ① Entrypoint

`@entrypoint(checkpointer=checkpointer)` : 将普通函数包装成 LangGraph 工作流。

- 它负责：
  - 管理工作流执行。
  - 管理 Interrupt。
  - 管理 Checkpoint。
  - 管理恢复执行。

#### ② Checkpointer

`checkpointer = InMemorySaver()`: 持久化组件。

#### ③ Thread ID

Thread ID 是工作流持久化的身份标识。

相同 Thread ID 的连续调用，可以读取之前保存的 Checkpoint。

不同 Thread ID 则代表不同的持久化执行上下文。

注意：Thread ID 不等于用户 ID，也不等于一次 HTTP 请求 ID。实际项目需要自行设计它们之间的关联关系和访问权限。

### 4.2 Entrypoint 的短期记忆

```python
from langgraph.func import entrypoint

@entrypoint(checkpointer=checkpointer)
def workflow(
    question: str,
    *,
    previous: str | None = None
):
    print("上一次结果:", previous)

    answer = f"回答问题: {question}"

    return entrypoint.final(
        value=answer,
        save=answer
    )
```

| 参数 / 方法                           | 作用                                   |
| ------------------------------------- | -------------------------------------- |
| previous                              | 读取同一 Thread 上一次保存的值         |
| entrypoint.final(value=..., save=...) | 返回当前结果，并指定下一次调用保存的值 |

- 第一次调用：`workflow.invoke("问题一", config)` 假设保存：save = "问题一的回答"
- 第二次调用：`workflow.invoke("问题二", config)` 此时：previous == "问题一的回答"

❗previous 不是完整的 State，也不是自动保存的全部历史消息，而是上一次调用通过 entrypoint.final 指定保存的值。

### 4.3. Injectable Parameters：运行时参数注入

Entrypoint 除了接收业务输入，还能请求 LangGraph 注入运行时对象。

| 参数            | 类型 / 作用                |
| --------------- | -------------------------- |
| previous        | 上一次调用保存的值         |
| config          | RunnableConfig，运行时配置 |
| store           | BaseStore，长期记忆存储    |
| writer          | StreamWriter，自定义流输出 |
| runtime         | 当前运行时对象             |
| runtime.context | 运行时上下文               |

```python
from langgraph.func import entrypoint

@entrypoint(checkpointer=checkpointer)
def workflow(
    question: str,
    *,
    config,
    store,
    writer,
    runtime
):
    user_id = runtime.context["user_id"]

    writer({
        "type": "status",
        "message": "正在处理"
    })

    return {
        "user_id": user_id,
        "question": question
    }
```

- 需要注意：
  - config：运行配置。
  - store：长期记忆能力。
  - writer：自定义流输出能力。
  - runtime：统一访问当前运行时信息的对象。

不要把这些参数当作业务输入。它们是 LangGraph 在执行时注入的。

### 4.4. Task：独立任务

@task 把一个普通函数声明为 LangGraph 任务。

```python
from langgraph.func import task

@task
def slow_computation(input_value: int) -> int:
    return input_value * 2

# -- 调用 ------------------------
future = slow_computation(10) # 返回的不是最终计算结果，而是一个类似 Future 的对象。

# -- 获取结果 --------------------
result = future.result()
# 异步版本：
result = await future
```

- 为什么不直接返回结果？

  因为 LangGraph 需要掌握任务的执行过程和结果，才能实现：
  - 任务结果持久化。
  - 中断后恢复。
  - 并行执行。
  - 任务级重试。
  - 任务级可观测性。

### 4.5 ask 的并发执行

```python
@entrypoint()
def workflow(city: str):
    # -- 先启动 ---
    weather_future = get_weather(city) # 只启动
    news_future = get_news(city)
    stock_future = get_stock("AAPL")
    # -- 再统一等待 --
    weather = weather_future.result() # .result() 的作用是等待并获取结果。
    news = news_future.result()
    stock = stock_future.result()

    return {
        "weather": weather,
        "news": news,
        "stock": stock
    }
```

## 五、Checkpoint、Resume 与恢复机制

### 5.1. 它不是从中断的 Python 代码行继续

```python
@entrypoint(checkpointer=checkpointer)
def workflow(question: str):
    a = task_a(question).result()

    value = interrupt("请审核")

    b = task_b(a, value).result()

    return b
```

- 执行流程：

  ```text
    workflow 开始
        ↓
    task_a 执行
        ↓
    保存 task_a 的结果
        ↓
    interrupt
        ↓
    暂停，等待人工审核
  ```

- 人工审核后恢复：

  ```text
    重新进入 workflow
        ↓
    task_a 对应的已完成结果从 Checkpoint 恢复
        ↓
    再次到达 interrupt
        ↓
    获取人工提交的 Resume Value
        ↓
    执行 task_b
        ↓
    返回结果
  ```

  ❗Functional API 的恢复是从 Entrypoint 开头重新 Replay，而不是从原来暂停的 Python 行继续执行。

  但是已经完成的 Task 和子图结果会从 Checkpoint 恢复，不会重新计算。

### 5.2. 必须使用 Task 包裹副作用

### 5.3. 为什么还需要幂等性？

即使使用 Task，也不能保证副作用绝对只执行一次。

例：支付后，没保存，程序崩溃了

Idempotency（幂等性）：相同操作执行多次，最终效果与执行一次相同【打标记】。

### 5.4. 序列化要求

当配置 Checkpointer 后，文档要求：

- Entrypoint 输入必须 JSON Serializable。
- Entrypoint 输出必须 JSON Serializable。
- Task 输出必须 JSON Serializable。

🔥用json对象

### 5.5. 确定性问题

不要把随机数、当前时间等不确定操作直接放在 Entrypoint 中。

## 六、人工审核（Human-in-the-loop）

```python
import time

from langgraph.checkpoint.memory import InMemorySaver
from langgraph.func import entrypoint, task
from langgraph.types import interrupt


@task
def write_essay(topic: str) -> str:
    time.sleep(1)

    return f"An essay about topic: {topic}"


@entrypoint(checkpointer=InMemorySaver())
def workflow(topic: str) -> dict:

    essay = write_essay(topic).result()

    is_approved = interrupt({
        "essay": essay,
        "action": "Please approve/reject the essay"
    })

    return {
        "essay": essay,
        "is_approved": is_approved
    }

# ==========================================================
from langgraph.types import Command

config = {
    "configurable": {
        "thread_id": "essay-001"
    }
}

# 首次执行
result = workflow.invoke("LangGraph", config)

# 人工审核后恢复
result = workflow.invoke(
    Command(resume=True),
    config
)
```

- 注意三个事情：
  1. Interrupt 会暂停工作流。
  2. 暂停可以持续很长时间，不需要一直占用原来的请求。
  3. Resume 时，已经完成的文章生成 Task 不需要重新计算。

## 七、代码解读：整合一个完整工作流

```python
from langgraph.checkpoint.memory import InMemorySaver
from langgraph.func import entrypoint, task
from langgraph.types import interrupt, Command


checkpointer = InMemorySaver()


@task
def retrieve_context(question: str) -> str:
    return f"检索到与 {question} 相关的资料"


@task
def generate_answer(question: str, context: str) -> str:
    return f"根据 {context}，回答：{question}"


@task
def save_answer(answer: str) -> str:
    # 这里模拟数据库写入
    return "保存成功"


@entrypoint(checkpointer=checkpointer)
def agent(question: str) -> dict:

    # 1. 检索
    context = retrieve_context(question).result()

    # 2. 生成
    answer = generate_answer(
        question,
        context
    ).result()

    # 3. 人工审核
    approved = interrupt({
        "answer": answer,
        "action": "是否批准"
    })

    # 4. 根据审核结果分支
    if approved:
        save_result = save_answer(answer).result()
    else:
        save_result = "审核未通过"

    # 5. 返回结果
    return {
        "answer": answer,
        "approved": approved,
        "save_result": save_result
    }
## == 调用 =========================================
config = {
    "configurable": {
        "thread_id": "user-001"
    }
}

# 开始执行
result = agent.invoke(
    "什么是 Functional API？",
    config
)

# 审核后恢复
result = agent.invoke(
    Command(resume=True),
    config
)
```

- Functional API 的设计思想：
  - 普通 Python 负责流程控制。
  - Task 负责独立工作单元。
  - Entrypoint 负责工作流生命周期。
  - Checkpointer 负责执行结果持久化。
  - Interrupt 负责暂停。
  - Command 负责恢复。

## 八、能力边界

Functional API 并不是 Graph API 的完全替代品。

### 8.1. 它擅长什么？

| 能力               | 支持情况 | 说明                            |
| ------------------ | -------- | ------------------------------- |
| 普通 Python 控制流 | 支持     | if / else、循环、函数调用       |
| Checkpoint         | 支持     | Entrypoint 和 Task 结果保存     |
| Interrupt / Resume | 支持     | 人工审核和恢复                  |
| Task 并发          | 支持     | Future-like 任务                |
| Task 重试          | 支持     | 可应用 Retry Policy             |
| 长期记忆           | 支持     | 通过 Store                      |
| 自定义流式输出     | 支持     | StreamWriter                    |
| 静态图可视化       | 不支持   | 没有 Graph API 那样的静态图结构 |

### 8.2. 它不擅长什么？

1. 复杂流程可视化

   ```python
   @entrypoint()
   def workflow(inputs):
       if inputs["type"] == "search":
           result = search()

       elif inputs["type"] == "sql":
           result = query_sql()

       else:
           result = call_llm()

       return result
   ```

   业务逻辑容易写，但没有静态图结构可以直接描述整个流程。

2. 复杂 Agent 编排
   - 例如：
     - Supervisor 管理多个 Agent。
     - 多个 Worker 动态分发任务。
     - 条件路由和循环。
     - 多个 Agent 之间共享状态。
     - 动态 Send 分发。
     - 多层子图协作。
       这些场景通常更适合 Graph API。

3. 共享状态管理
   Graph API 有明确的 State Schema 和 Reducer。

   Functional API 更倾向于使用普通局部变量和函数返回值。

   因此，如果工作流中有大量节点需要共享和更新状态，Graph API 的结构通常更清晰。

## 九、与 Graph API、普通 Python 的对比

| 对比维度   | 普通 Python   | Functional API            | Graph API               |
| ---------- | ------------- | ------------------------- | ----------------------- |
| 流程组织   | 函数          | 函数                      | 图                      |
| 流程控制   | Python 控制流 | Python 控制流             | Edge / 条件边 / Command |
| 状态管理   | 自己维护      | 局部变量、previous、Store | State Schema            |
| 执行入口   | 函数          | Entrypoint                | Compiled Graph          |
| 任务管理   | 自己实现      | Task                      | Node                    |
| 并发       | 自己实现      | Task Future               | Send 等图执行机制       |
| 持久化     | 自己实现      | Checkpointer              | Checkpointer            |
| 人工介入   | 自己实现      | Interrupt                 | Interrupt               |
| 静态流程图 | 无            | 无                        | 支持                    |
| 适合场景   | 普通业务代码  | 改造已有工作流            | 新建复杂 Agent          |

- 准确的理解

  ```text
  Graph API
      ↓
  用图结构定义执行逻辑
  ============================================
  Functional API
      ↓
  用 Python 函数定义执行逻辑
  ```

  两者都可以使用 LangGraph 的运行时能力，但组织工作流的方式不同。

## 十、自主可控性：是否绑定 LangSmith？

### 10.1 自主可控性分析

| 能力                    | 自主部署可能性 | 说明                                    |
| ----------------------- | -------------- | --------------------------------------- |
| Functional API          | 高             | 本地 Python 包                          |
| Entrypoint / Task       | 高             | 本地运行                                |
| Checkpoint              | 高             | 可自建持久化后端                        |
| Store                   | 高             | 可使用自建存储                          |
| Interrupt / Resume      | 高             | 可由自己的服务管理                      |
| 自定义 Streaming        | 高             | 可自行实现前后端链路                    |
| LangSmith Observability | 可选集成       | 不使用 LangSmith 就需要自行建设可观测性 |
| LangSmith Cloud 部署    | 平台绑定       | 使用其托管基础设施                      |

<img src='./img/langGraph-8.1-自主可控的FunctionalAPI架构.png' alt='自主可控的FunctionalAPI架构' width=800 />

- 这里有几个架构边界：
  1. FastAPI 负责用户身份、权限、租户隔离，不应该因为使用 Functional API 就把这些职责交给 Agent。
  2. Checkpointer 保存工作流执行状态，不等于业务数据库。
  3. Redis 不应该未经设计就代替 Checkpointer。
  4. 人工审核需要自己的业务审核记录、审核人身份和权限校验。
  5. LangSmith 可以作为可选的可观测性工具，而不是整个系统运行的必要条件。

### 10.2 建议

如果目标是长期维护企业级 Agent 平台：

- 新建 Agent：优先 Graph API。
- 已有 Python Agent：可以用 Functional API 接入。
- 可观测性：尽量保留 OpenTelemetry 等开放标准的接入能力。
- 持久化：自己管理 PostgreSQL 等基础设施。
- 部署：FastAPI + LangGraph 自托管。
- LangSmith：作为可选工具，不作为核心架构依赖。

## 十一、总结

<img src='./img/langGraph-8.1-FunctionalAPI核心知识体系.png' alt='FunctionalAPI核心知识体系' width=800 />

- 最值得记住的五句话
  1. @entrypoint：把普通 Python 函数变成 LangGraph 工作流。
  2. @task：把独立工作单元交给 LangGraph 管理。
  3. Checkpointer：保存工作流执行状态和已完成任务结果。
  4. Resume：从 Entrypoint 开头 Replay，恢复已完成任务结果，而不是从原 Python 行继续。
  5. 幂等性：Task 不能保证外部副作用绝不重复，外部写操作必须考虑重复执行。
