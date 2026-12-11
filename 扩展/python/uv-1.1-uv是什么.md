# 2.1 Python 包管理与项目管理工具

## 二、为什么需要 uv？

### 2.1 传统 Python 开发的问题

- 问题一：工具分散。
- 问题二：依赖管理不够完整。
- 问题三：环境一致性问题。
- 问题四：性能问题。

### 2.2 uv 解决了什么？

uv 将这些操作整合起来：

```bash
uv init my-project
cd my-project
uv add fastapi sqlalchemy uvicorn
uv run uvicorn main:app --reload
```

- uv 会负责：
  1. 管理项目配置。
  2. 解析项目依赖。
  3. 维护锁文件。
  4. 创建或更新虚拟环境。
  5. 安装项目依赖。
  6. 在项目环境中执行命令。

原来需要多个工具配合完成的工作，现在可以通过 uv 统一管理。

### 2.3 为什么 uv 使用 Rust？

主要是性能和资源效率。

uv 本身不依赖用户预先安装 Python 才能安装，但你的 Python 应用仍然需要 Python 解释器。

## 三、层级关系：uv 的整体架构

### 3.1 从整体架构看

<img src='./img/uv的整体架构.png' alt='uv的整体架构' width=800 />

uv主要负责准备 Python 应用的运行环境和依赖。

真正执行 FastAPI、LangGraph 代码的，仍然是 Python 解释器。

### 3.2 uv 项目中的三个关键文件

```text
my-project/
│
├── .venv/
│   └── 项目虚拟环境【实际 Python 运行环境】
│
├── pyproject.toml
│   └── 项目配置和依赖声明【声明项目和直接依赖】
│
├── uv.lock
│   └── 完整依赖锁定信息【锁定解析后的依赖版本】
│
├── src/
│   └── my_project/
│       └── __init__.py
│
└── README.md
```

特别强调：uv.lock 应该提交到 Git，.venv 不应该提交到 Git。

因为前者是团队共享的依赖版本依据，后者是每个人本机实际生成的运行环境。

#### 3.2.1 pyproject.toml：声明我要什么

```toml
[project]
name = "my-project"
version = "0.1.0"
requires-python = ">=3.11"
dependencies = [
    "fastapi>=0.115",
    "sqlalchemy>=2.0",
    "uvicorn>=0.30",
]
```

- 它描述的是：
  - 项目叫什么。
  - 支持什么 Python 版本。
  - 直接依赖哪些第三方包。
  - 依赖允许什么版本范围。

#### 3.2.2 uv.lock：明确最终使用什么

```toml
version = 1
revision = 3

[[package]]
name = "fastapi"
version = "0.115.6"
```

这里只是简化示意，真实锁文件还包含依赖关系、来源、平台标记及其他元数据。

它记录依赖解析后的具体结果。

uv.lock 会锁定整个依赖图，而不只是你手动安装的几个包。

#### 3.2.3 .venv：真正运行代码的地方

```text
.venv/
├── bin/
│   ├── python
│   ├── pip
│   └── uvicorn
│
└── lib/
    └── python3.11/
        └── site-packages/
```

它是一个隔离的 Python 环境。不同项目可以使用不同版本的依赖，而不会直接互相污染。

#### 三个东西的关系

```bash
pyproject.toml: 我想安装哪些依赖？允许哪些版本？
    │ 依赖解析
    ▼
uv.lock: 最终确定使用哪些版本及依赖关系？
    │ uv sync
    ▼
.venv: 把依赖实际安装到哪里？
    │
    ▼
Python 应用运行
```

## 四、工作原理：uv 到底是怎么工作的？

### 4.1 依赖安装原理

假设执行：`uv add fastapi`

- 背后大致发生以下事情：
  1. 读取项目配置: 读取 pyproject.toml，确定项目使用的 Python 版本和已有依赖。
  2. 依赖解析: 确定 FastAPI 以及它的间接依赖所需要的版本，处理版本冲突。
  3. 更新锁文件: 将解析结果写入 uv.lock。
  4. 下载依赖: 从 PyPI 或配置的包仓库下载对应文件。
  5. 利用全局缓存: 检查本地是否已有对应包，尽量复用缓存。
  6. 同步虚拟环境: 将所需依赖安装到项目的 .venv 中。

- 这里有两个重要概念。
  1. 依赖解析（Dependency Resolution）
     - 解决：1、A 需要 B >= 2.0; 2、C 需要 B < 3.0;
     - 那么 B 应该安装什么版本？
     - uv 需要找到满足所有依赖约束的版本组合。

  2. 依赖同步（Dependency Synchronization）
     - 解决：
       1. 锁文件要求安装哪些依赖？
       2. 当前虚拟环境实际安装了哪些依赖？
       3. 两者如何保持一致？

     这就是 uv sync 的主要工作。

### 4.2 为什么 uv 这么快？

| 技术         | 作用                   |
| ------------ | ---------------------- |
| Rust 实现    | 减少工具自身运行开销   |
| 并发下载     | 提高网络下载效率       |
| 全局缓存     | 避免重复下载和重复构建 |
| 依赖解析优化 | 提高版本求解效率       |
| 安装优化     | 减少文件复制等操作开销 |

- 全局缓存机制:
  - 缓存复用不意味着多个项目共用一个虚拟环境。每个项目仍然拥有独立的依赖环境。
  - uv 会根据操作系统、文件系统和缓存策略，采用硬链接、克隆或复制等方式完成安装。

## 六、能力边界：uv 能做什么，不能做什么？

### 6.1 能力范围

| 能力                 | uv 是否支持 |
| -------------------- | ----------- |
| 安装 Python          | 支持        |
| 创建虚拟环境         | 支持        |
| 安装 Python 包       | 支持        |
| 依赖版本解析         | 支持        |
| 锁定依赖版本         | 支持        |
| 管理项目配置         | 支持        |
| 管理多项目 Workspace | 支持        |
| 构建 Python 包       | 支持        |
| 发布 Python 包       | 支持        |
| 运行 Python 脚本     | 支持        |
| 管理 Python Web 服务 | 不负责      |
| 管理数据库           | 不负责      |
| 管理 Docker 容器     | 不负责      |
| 管理 AI 模型推理     | 不负责      |

### 6.2 uv 不等于 Docker

uv 管理 Python 依赖，Docker 管理应用运行环境。两者可以配合使用。

## 九、总结：应该如何使用 uv

### 9.1 推荐的开发流程

1. 安装 Python 和 uv

   `uv python install 3.11`

2. 创建项目

   ```bash
   uv init  ai-backend
   cd ai-backend
   uv python pin 3.11
   ```

3. 安装依赖

   ```bash
   uv add fastapi uvicorn
   uv add sqlalchemy redis
   uv add langgraph
   ```

4. 安装开发依赖

   `uv add --dev pytest ruff`

5. 同步环境

   `uv sync`

6. 运行项目

   `uv run uvicorn app.main:app --reload`

7. 提交 Git

   提交 pyproject.toml、uv.lock 和项目源代码，不提交 .venv。

### 9.2 生产环境推荐工作流

1. 开发环境：

   ```bash
   uv add fastapi
   uv add sqlalchemy
   uv add langgraph
   ```

2. 提交：

   ```bash
   git add pyproject.toml uv.lock
   git commit -m "chore: update dependencies"
   ```

3. CI/CD 或 Docker 构建环境：

   `uv sync --locked --no-dev`

4. 启动：

   `uv run --no-sync uvicorn app.main:app --host 0.0.0.0 --port 8000`

- 这里有一个细节：
  - --locked：确保依赖锁文件没有过期。
  - --no-dev：不安装开发依赖。
  - --no-sync：启动时不再尝试同步环境。
    1. 防止开发依赖被“悄悄”装回来（最关键）
    2. 避免运行时的网络请求与延迟
    3. 确保环境的“不可变性”

  这样可以将依赖安装和应用启动分开。

🔥 一句话总结：在 Docker 或 CI/CD 流程中，环境已经在 uv sync 阶段准备完美了，--no-sync 就是告诉 uv：“别多管闲事，直接用我现在的环境跑代码。”

### 一句话总结

uv 解决的是 Python 项目从解释器、虚拟环境、依赖解析、依赖锁定到运行环境同步这一整套基础设施问题。

uv 作为 Python 项目管理工具，FastAPI 作为 Web 后端框架，SQLAlchemy 作为 ORM，LangGraph 作为 Agent 编排框架，Docker 作为部署容器。
