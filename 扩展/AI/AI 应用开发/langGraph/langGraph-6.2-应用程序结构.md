# langGraph-6.2-应用程序结构

## 一、概念理解

### 1.1 Application Structure（应用结构）

为了让 LangGraph 应用能够被运行和部署，项目应该如何组织代码、依赖和配置。

<img src="./img/langGraph-6.2-应用程序结构.png" alt='应用程序结构' width=800 />

这四部分解决的是不同问题：

| 组成                  | 解决的问题                 |
| --------------------- | -------------------------- |
| Graphs                | Agent 怎么工作？           |
| langgraph.json        | Agent 从哪里加载？         |
| Dependencies          | Agent 运行需要什么？       |
| Environment Variables | Agent 运行时使用什么配置？ |

❗注意：`.env` 是可选的，依赖文件也不一定必须叫 requirements.txt。

### 1.2. 什么是 LangSmith Agent Server？

- 区分两个概念：
  - LangGraph：构建 Agent 工作流的框架。
  - LangSmith Agent Server：运行、管理 LangGraph 应用的服务端运行环境。

- Agent Server 负责的事情包括：
  - 加载 Graph。
  - 接收 Agent 调用请求。
  - 管理 Agent 执行。
  - 支持长时间运行的 Agent。
  - 管理持久化、任务执行等运行时能力。
  - 提供部署和扩缩容能力（托管环境）。

可以先理解成：LangGraph 是你编写 Agent 的地方，Agent Server 是承载 Agent 的运行平台。

但不要把 Agent Server 和 LangSmith Studio 混为一谈：Studio 更偏向开发调试和可视化交互。

## 二、层级关系

<img src ="./img/langGraph-6.2-层级关系.png" alt="层级关系" width=800 />

langgraph.json 并不负责定义 Graph，也不负责安装所有依赖的实际过程。

- 它更像一份应用声明，告诉 LangGraph CLI：
  - 应用依赖是什么。
  - Graph 入口在哪里。
  - 环境变量从哪里读取。
  - 是否还有其他运行环境配置。

实际安装依赖和启动服务，是 CLI、构建工具以及运行环境协作完成的。

## 三、工作原理

### 3.1. LangGraph 是如何识别应用的？

当你执行 LangGraph CLI 的本地启动命令时，可以将整体过程理解为：

1. 读取配置： CLI 在当前目录查找 langgraph.json，解析应用配置。

2. 准备依赖： 根据依赖声明和项目依赖文件准备 Python 运行环境。

3. 加载环境变量： 在本地开发环境中，根据 env 指定的文件加载环境变量。

4. 导入 Graph： 根据 graphs 指定的 Python 文件路径和变量名称，导入 Graph。

5. 交给 Agent Server： Agent Server 加载 Graph，并提供统一的运行时接口。

6. 接收调用请求： 客户端通过服务端接口调用对应的 Graph。

注意：这是逻辑上的执行流程，不代表 CLI 内部严格只有这六个步骤。依赖安装、环境准备等也可能发生在构建阶段。

### 3.2. langgraph.json 的核心配置

```json
{
  "dependencies": ["langchain_openai", "./your_package"],
  "graphs": {
    "my_agent": "./your_package/your_file.py:agent",
    "my_agent2": "./your_package/your_file.py:make_graph" // 调用工厂函数创建 Graph。
  },
  "env": "./.env"
}
```

#### 3.2.1 dependencies：依赖声明

这里有两种不同的依赖：

| 写法             | 含义                                                        |
| ---------------- | ----------------------------------------------------------- |
| langchain_openai | Python 包依赖 【外部包：uv从下载的包】                      |
| ./your_package   | 项目中的本地 Python 包 【本地包：项目里放自己代码的文件夹】 |

`dependencies` 里的 `"./your_package"` 是在告诉 LangGraph：这`个本地包是我自己的代码，构建/部署时请把它一起包含进去`，这样 `graphs` 里引用的 `your_file.py:agent` 才能被找到。

- 为什么还需要 requirements.txt 或 pyproject.toml？

  因为两者的职责并不完全相同。
  - langgraph.json 的 dependencies：告诉工具“去哪找”

    它负责告诉 LangGraph CLI（命令行工具）构建应用时需要关注哪些位置。
    - 当写 "./your_package" 时，是在说：“我的代码在这里，请把它包含进去”。
    - 当写 "." 时，是在说：“请去当前目录下找依赖定义文件（比如 requirements.txt）”。

  - requirements.txt / pyproject.toml：告诉包管理器“装什么”
    当 LangGraph 通过 dependencies 的指引找到这个文件后，就会调用 pip 或 uv 去读取它，然后`真正下载并安装`里面列出的每一个包。

langgraph.json 的 dependencies 字段指向包含 requirements.txt 的目录（通常是 "."），CLI 随后自动找到该文件并安装其中的依赖。如果只写 langgraph.json 里的包名而不提供依赖文件，或者只有依赖文件而不在 langgraph.json 中正确指引，构建都可能失败。

#### 3.2.2 graphs：Graph 入口声明

```text
"my_agent": "./your_package/your_file.py:agent"
└───┬───┘    └────────────┬────────────┘ └─┬─┘
 Graph ID           Python 文件路径        Python 文件中的变量名称
```

告诉 LangGraph：去这个 Python 文件中，找到名为 agent 的变量，把它作为一个可运行的 Graph 加载。

- 这里有两个不同的名称：
  - my_agent：LangGraph 应用对外使用的 Graph ID。
  - agent：Python 模块中真实存在的对象名称。

  ❗Graph ID 不要求与 Python 变量名称相同。

- 官方支持两种入口：
  1. 已经编译好的 Graph 对象。
  2. 用于创建 Graph 的函数。

```python
def make_graph():
    builder = StateGraph(dict)

    # 添加节点和边

    return builder.compile()
```

#### 3.2.3 env：环境变量文件

本地部署和生产部署的环境变量管理方式不同。

| 场景     | 环境变量来源                       |
| -------- | ---------------------------------- |
| 本地开发 | 可以通过 env 指定 .env             |
| 生产部署 | 通常在部署环境中配置环境变量或密钥 |

### 3.3 dockerfile_lines：系统依赖

Python 包依赖和系统依赖不是一回事。

```text
应用运行环境
│
├── Python 依赖
│   ├── langgraph
│   ├── langchain
│   └── psycopg
│
└── 系统依赖
    ├── 系统动态库
    ├── 系统工具
    └── 其他二进制组件
```

dockerfile_lines 用于向 LangGraph 的 Docker 构建过程添加 Dockerfile 指令。

这也意味着：部署环境不一定只需要 Python 包管理器，还可能需要操作系统层面的准备。

## 四、代码解读：结合你的 Python + uv + src 项目结构

```text
my-agent/
│
├── src/
│   └── my_agent/
│       ├── __init__.py
│       │
│       ├── graphs/
│       │   ├── __init__.py
│       │   └── assistant.py
│       │
│       ├── nodes/
│       │   ├── __init__.py
│       │   └── task_nodes.py
│       │
│       ├── tools/
│       │   ├── __init__.py
│       │   └── search.py
│       │
│       ├── schemas/
│       │   ├── __init__.py
│       │   └── state.py
│       │
│       └── config/
│           ├── __init__.py
│           └── settings.py
│
├── tests/
│
├── .env
├── .env.example
├── .gitignore
├── pyproject.toml
├── uv.lock
└── langgraph.json
```

### 4.1 pyproject.toml

```bash
[project]
name = "my-agent"
version = "0.1.0"
requires-python = ">=3.11"
dependencies = [
    "langgraph",
    "langchain-openai",
    "python-dotenv",
]

[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

[tool.hatch.build.targets.wheel]
packages = ["src/my_agent"]
```

这里使用 src 布局的好处是：

- 避免直接从项目根目录意外导入未安装的源码。
- 明确 Python 包边界。
- 方便测试、打包和部署。
- 适合后续扩展多个 Agent 和公共模块。

### 4.2 assistant.py

```python
from langgraph.graph import StateGraph, START, END

from my_agent.schemas.state import AgentState
from my_agent.nodes.task_nodes import process_task


def build_graph():
    builder = StateGraph(AgentState)

    builder.add_node("process_task", process_task)

    builder.add_edge(START, "process_task")
    builder.add_edge("process_task", END)

    return builder.compile()


# 提供给 LangGraph 加载的 Graph 对象
agent = build_graph()
```

### 4.3 langgraph.json

```json
{
  "dependencies": ["."],
  "graphs": {
    "assistant": "src/my_agent/graphs/assistant.py:agent"
  },
  "env": ".env"
}
```

这里的 "." 表示项目根目录作为本地项目依赖，由项目自身的 pyproject.toml 提供包定义。

❗注意：采用这种写法时，需要保证项目包可以正确安装，且构建配置能够识别 src/my_agent。

### 4.4. 启动

```bash
uv sync

uv run langgraph dev
```

这里：

- uv sync：根据 pyproject.toml 和 uv.lock 准备项目环境。
- uv run：在 uv 管理的环境中执行命令。
- langgraph dev：启动 LangGraph 本地开发服务。

`uv add "langgraph-cli[inmem]"`: [inmem] 表示使用内存模式相关依赖，适合本地开发和体验，并不意味着生产环境就有完整的持久化能力。

## 五、总结

Graph API：应用内部的执行模型。

Application Structure：应用外部的工程组织模型。

Agent Server：应用的服务端运行模型。

LangSmith Hosting：应用的托管部署模型。
