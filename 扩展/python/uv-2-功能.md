# 功能

## 一、Python 版本【 管“Python 解释器本身”】

安装和管理 Python 本身。

- `uv python install xx yy`: 安装 Python 版本。
- `uv python list`: 查看可用和已安装的 Python 版本。
- `uv python find`: 查找已安装的 Python 版本。
- `uv python pin xx`: 将当前项目锁定为使用特定的 Python 版本。
- `uv python uninstall xx`: 卸载 Python 版本。

| 命令                   | 管什么                                              | 例子                               |
| ---------------------- | --------------------------------------------------- | ---------------------------------- |
| uv python install 3.12 | 下载安装某个 Python 版本到 uv 的管理目录            | 本机没有 3.12，先把它装上          |
| uv venv --python 3.12  | 创建虚拟环境，并指定用哪个 Python 版本              | 给当前项目建一个基于 3.12 的 .venv |
| uv python pin 3.12     | 固定项目默认 Python 版本，写入 .python-version 文件 | 让这个项目以后默认都用 3.12        |

- uv python install xx: 是“把解释器装到机器上”；
- uv venv --python xx: 是“为某个环境选用哪个解释器”【只管“这一次”】；
- uv python pin xx: 是“给项目贴个标签，声明我要求用哪个版本”【管“以后默认”】。
  - 产生 .python-version 文件

### 1.1 `.venv`

- 当创建虚拟环境时，uv 会在 `.venv` 目录里放一个`指向系统或 uv 托管 Python 解释器的链接（或轻量配置）`，而不是把整个解释器复制过来;
  - 激活或使用 .venv 时，启动的其实是那个外部解释器，但解释器会被告知: “先看 .venv 里的 site-packages”。

- `.venv` 的作用: 让这个解释器在运行时`优先去 .venv 内部的 site-packages 里找包`，从而实现依赖隔离。
  - `指向依赖（真正的隔离区）`: .venv/lib/python3.x/site-packages/ 里装着这个项目用 uv add 安装的所有第三方包。这是 .venv 最核心的内容。
  - `指向你的代码（注册，而非复制）`: 通过 uv run 或可编辑安装，.venv 里会留下一个“入口记录”（比如 .pth 文件），告诉解释器: “这个项目的源码目录也要加入 sys.path”。你的代码仍然在项目目录里，.venv 只是记住了它的位置，方便 import。
  - .venv 不是一根两端连接的“线”，而是一个环境配置: 它让借来的解释器在运行时，优先去 .venv 自己的 site-packages 找依赖，同时把项目源码目录也加入搜索路径。解释器本身没被复制，代码也没被复制，被“隔离”和“定向”的是查找包的路径。

- 2种方式
  1. 普通安装: `pip install .`: 这种情况下，你的代码会被复制到 .venv 的 site-packages 目录里；
     - 部署或发布
     - pip 会像安装第三方包一样，把你项目里的 Python 文件拷贝一份进去。之后如果你修改了项目目录里的源码，.venv 里那份旧的副本不会自动更新，必须重新运行 pip install . 才会生效。

  2. 可编辑安装: `pip install -e .`: 这种情况下，你的代码不会被复制。这才是开发时常用的方式。
     - 开发调试
     - pip 只会在 .venv 的 site-packages 里放一个“标记文件”（比如 .pth 文件或链接），告诉 Python 解释器: “当你想 import 我的包时，请直接去项目源码目录里找”。所以你修改项目里的代码后，效果是立即生效的，不需要重新安装。

## 二、管“项目依赖”

创建和处理 Python 项目，即包含 pyproject.toml 的项目。

- `uv init xx`: 创建一个新的 Python 项目。
- `uv add xx`: 为项目添加依赖项。
- `uv remove xx`: 从项目中移除依赖项。
- `uv sync`: 将项目的依赖项与环境同步。
- `uv lock`: 为项目的依赖项创建锁文件。
- `uv run xx`: 在项目环境中运行命令。
- `uv tree xx`: 查看项目的依赖树。
- `uv build xx`: 将项目构建为分发包。
- `uv publish xx`: 将项目发布到包索引。

作用: 往当前项目的 pyproject.toml 里添加依赖，并更新 uv.lock，再安装到项目的 .venv 里。

场景: 你在写一个项目，需要 langchain_openai，就 uv add langchain_openai。

关键: 它改的是项目文件，依赖跟着项目走，别人克隆项目后 uv sync 就能还原。

## 三、管“全局工具”

运行和安装发布到 Python 包索引的工具，例如 ruff 或 black。

- `uvx / uv tool run xx`: 在临时环境中运行工具。
- `uv tool install xx`: 在用户层面安装工具。
- `uv tool uninstall xx`: 卸载工具。
- `uv tool list`: 列出已安装的工具。
- `uv tool update-shell xx`: 更新 shell 以包含工具可执行文件。

作用: 把某个包安装成全局可用的命令行工具，装进 uv 的独立工具环境，不污染任何项目。

场景: 你只是想用 ruff、black、langgraph 这类带命令行的工具，而不是在代码里 import 它们。

关键: 它和项目依赖是隔离的，不写进项目的 pyproject.toml。

#### 3.1 工具隔离

uv tool install 是用户级（user-wide）的全局安装，不是项目级的【类似node的npm install -g】。

“全局工具环境”可以理解为一个专门用来存放命令行工具的、独立且持久的隔离空间。它跟你之前接触的项目环境（.venv）是分开的，互不干扰。

1. `建一个专属的、持久保留的隔离环境`: 这个环境不在你的项目文件夹里，也不在系统全局的 Python site-packages 里，而是放在 uv 自己的工具目录下（比如 Linux 的 ~/.local/share/uv/tools/）。这个环境是专门给这个工具用的，独立且不会被自动删除。

2. `把命令“挂”到你的系统 PATH 上`: 它把这个工具的可执行文件（比如 ruff 命令）链接到系统的可执行目录里。这样你在`任何终端、任何文件夹`下敲 ruff，都能直接运行它。

- 用 uvx ruff check .（推荐）: 一次性，临时的
- 用 uv tool install ruff: 适合你每天都要用、频繁用，或者别的程序/脚本需要依赖这个 ruff 命令时。装一次，以后直接敲命令就行。

## 四、实用工具

管理和检查 uv 的状态，例如缓存、存储目录或执行自我更新

- `uv cache clean`: 删除缓存条目。
- `uv cache prune`: 删除过期的缓存条目。
- `uv cache dir`: 显示 uv 缓存目录路径。
- `uv tool dir`: 显示 uv 工具目录路径。
- `uv python dir`: 显示 uv 已安装的 Python 版本路径。
- `uv self update`: 将 uv 更新到最新版本。

## uv add xx 🆚 uv tool install xx

| 命令               | 作用范围       | 装在哪                          |
| ------------------ | -------------- | ------------------------------- |
| uv add xx          | 项目级         | 项目文件夹下的 .venv 里         |
| uv tool install xx | 用户级（全局） | uv 的专属工具目录，命令全局可用 |

## 五、pip 接口

手动管理环境和包——旨在用于遗留工作流，或高级命令无法提供足够控制的情况。

1. 创建虚拟环境（替代 venv 和 virtualenv）

   `uv venv`: 创建一个新的虚拟环境。

2. 管理环境中的包（替代 pip 和 pipdeptree）
   - `uv pip install`: 在当前环境中安装包。
   - `uv pip show`: 显示已安装包的详细信息。
   - `uv pip freeze`: 列出已安装的包及其版本。
   - `uv pip check`: 检查当前环境中的包是否兼容。
   - `uv pip list`: 列出已安装的包。
   - `uv pip uninstall`: 卸载包。
   - `uv pip tree`: 查看环境的依赖树。

3. 锁定环境中的包（替代 pip-tools）
   - `uv pip compile`: 将需求编译为锁文件。
   - `uv pip sync`: 将环境与锁文件同步。

## 五、代码解读：uv 的常用命令

### 5.1 安装 uv

1. macOS：`curl -LsSf https://astral.sh/uv/install.sh | sh`
2. 检查版本：`uv --version`

### 5.5.2 Python 版本管理

1. 安装 Python：`uv python install 3.11`
2. 查看已安装版本：`uv python list --only-installed`

### 5.3 项目初始化

1. 创建项目：`uv init my-project` `cd my-project`
2. 指定 Python 版本：`uv python pin 3.11`
   - 这个命令会生成 .python-version 文件。
   - ❗注意：.python-version 是版本选择提示，不等于虚拟环境，也不等于依赖锁文件。

- 典型项目结构：

  ```text
  my-project/
  ├── .python-version
  ├── pyproject.toml
  ├── main.py
  └── README.md
  ```

- 如果要使用 src 布局，可以：`uv init my-project`, 生成可安装的 Python 包项目结构。

### 5.4 添加依赖

1. 安装 FastAPI：`uv add fastapi`
2. 安装 SQLAlchemy：`uv add sqlalchemy`
3. 添加开发依赖：`uv add --dev pytest ruff`

- ❗注意: uv add 和 uv pip install 的区别：

  | 命令                   | 作用                                 |
  | ---------------------- | ------------------------------------ |
  | uv add fastapi         | 修改项目依赖声明，并更新锁文件和环境 |
  | uv pip install fastapi | 类似 pip，直接向当前环境安装         |
  | uv remove fastapi      | 从项目依赖声明中移除                 |
  | uv sync                | 根据项目配置和锁文件同步环境         |

  在正式项目中，优先使用 uv add 管理依赖。

### 5.5 删除依赖：`uv remove fastapi`

### 5.6 查看依赖树：`uv tree`

### 5.7 锁定依赖: `uv lock`

作用：根据 pyproject.toml 解析依赖 并更新 uv.lock。

### 5.8 同步环境

- 同步环境：`uv sync`
- 严格按照已有锁文件同步：`uv sync --locked`

* 两者区别：
  - uv sync：让实际环境符合项目依赖要求。
  - uv sync --locked：要求锁文件已经是最新的，不允许悄悄更新锁文件。

  这个区别在 CI/CD 中非常重要。

### 5.9 运行项目

1. `uv run python main.py`
2. 运行 FastAPI：`uv run uvicorn main:app --reload`

- 运行测试：`uv run pytest`
- 运行 Ruff：`uv run ruff check .`

* uv run 的特点是：
  1. 在执行命令前，确保项目环境满足所需的依赖状态。
  2. 不需要每次手动激活虚拟环境。

### 5.10 独立运行 CLI 工具

例如 Ruff：`uvx ruff check .`

或

```bash
uv tool install ruff
ruff --version
```

| 命令            | 行为               |
| --------------- | ------------------ |
| uvx             | 临时运行工具       |
| uv tool install | 安装工具供长期使用 |

🔥 不需要为了使用 Ruff ，而把 Ruff 安装到每一个项目中。它可以有独立的工具环境。

### 5.11 pip 兼容模式

uv 也支持传统 pip 风格：

```bash
uv venv
uv pip install fastapi
uv pip freeze
```

从 requirements.txt 安装：`uv pip install -r requirements.txt` 或者：`uv pip sync requirements.txt` 这个功能适合逐步迁移旧项目。
