# Python工具

## 工具对比表

### 1 uv vs pip

| 比较            | uv       | pip                      |
| --------------- | -------- | ------------------------ |
| 安装速度        | 通常更快 | 相对较慢                 |
| Python 包安装   | 支持     | 支持                     |
| 依赖解析        | 支持     | 支持                     |
| 锁文件          | uv.lock  | 原生没有项目级统一锁文件 |
| 虚拟环境        | 支持     | 通常配合 venv            |
| Python 版本管理 | 支持     | 不负责                   |
| 项目管理        | 支持     | 不负责                   |
| CLI 工具管理    | 支持     | 通常配合 pipx            |

> 新项目直接用 uv；旧项目可以用 uv pip 逐步迁移。uv 没有让 pip 和 venv 失去价值，而是整合了多个工具的职责。

### 2 uv vs Conda

| 比较                  | uv              | Conda        |
| --------------------- | --------------- | ------------ |
| Python 包管理         | 强              | 强           |
| Python 版本管理       | 支持            | 支持         |
| 非 Python 二进制/C 库 | 非主要目标/有限 | 支持         |
| CUDA 环境             | 非主要职责      | 可管理相关包 |
| 科学计算生态          | 支持 Python 包  | 生态成熟     |

> NumPy/Pandas/FastAPI/LangGraph 用 uv 通常足够；涉及复杂 CUDA/MKL/系统级 C/C++ 依赖时 Conda 更合适。

### 3 管理工具排名

| 排名 | 工具             | 定位     | 评价              | 镜像体积  | 冷启动   | 构建时间 |
| ---- | ---------------- | -------- | ----------------- | --------- | -------- | -------- |
| 🥇   | uv               | 全家桶   | 🚀 未来标准       | 100∼180MB | 1.2∼2.8s | <45s     |
| 🥈   | venv + pip-tools | 稳定组合 | 🧱 企业保守首选   | 90∼150MB  | 1.8∼3.5s | <90s     |
| 🥉   | poetry           | 项目管理 | ⚠️ 逐渐被 uv 替代 | 450∼800MB | 8∼15s    | 3∼7min   |
| ❌   | pipenv           | 已过气   | 基本淘汰          | 600MB+    | 12s+     | 5min+    |
| 💀   | conda            | 科学计算 | ❗仅限特定领域    | 1.2∼3GB   | 25∼60s   | 8∼20min  |

- 一句话：
  - uv = Python 世界的 npm + cargo；
  - conda 是“重型武器”，解决系统级依赖（C 库），不是日常工具。

### 4 现代工具链替代（2026）

| 类别            | 传统/内置                           | 现代推荐                                         | 核心优势                          |
| --------------- | ----------------------------------- | ------------------------------------------------ | --------------------------------- |
| 包与环境        | pip / virtualenv / poetry           | **uv**                                           | 毫秒级、统一                      |
| 代码检查+格式化 | Flake8 / Black / isort / pydocstyle | **Ruff**（Python 的 eslint）                     | 快 10–100 倍，800+ 规则，自动修复 |
| 类型检查        | mypy / pyright                      | **pyright**（成熟）· **ty**（Astral 预览，更快） | 大库高性能扫描                    |
| CLI             | argparse / click                    | **Typer**                                        | 基于类型提示，开发快              |
| 终端输出        | print                               | **Rich**                                         | 表格/颜色/Markdown                |
| 数据处理        | Pandas                              | **Polars**                                       | Rust 内核，更快省内存             |
| HTTP            | requests                            | **httpx**                                        | 支持异步，现代标准                |
| 数据校验        | 手动 if/else                        | **Pydantic v2**                                  | 自动类型检查                      |

## 定位

- uv 与 uvicorn：
  - uv 管项目依赖与环境（包/项目管理器）；
  - uvicorn 是跑 Web 应用的 ASGI 服务器。名字像，职责完全不同。

```bash
# 五个最常用命令
uv init my-project          # 建项目
uv add fastapi sqlalchemy   # 加依赖（改声明 + 锁 + 环境）
uv sync --locked            # 按锁文件同步（CI/生产）
uv run uvicorn main:app     # 在项目环境里跑命令
uvx ruff check .            # 临时跑 CLI 工具
```

- 三句话定位
  1. uv 是 Python 工具链的统一入口：环境 + 依赖 + 项目 + 工具 + Python 版本，五合一。
  2. 它不替代 Python 解释器，也不替代 Docker；它准备的是“Python 应用运行所需的环境与依赖”。
  3. 核心价值是“声明 → 锁定 → 同步 → 运行”的可复现闭环：`pyproject.toml` + `uv.lock` 进 Git，`.venv` 不进 Git。

- 三个“不要”
  1. ❌ 不要把 `.venv` 提交到 Git。
  2. ❌ 不要在正式项目里用 `uv pip install` 代替 `uv add`。
  3. ❌ 不要在 CI 里用裸 `uv sync` 而不加 `--locked`。

## 一、uv 是什么

### 1.1 定义与定位

uv 是用 Rust 编写的 Python “包管理和项目管理“工具，目标是把原来分散在不同工具中的功能整合到一个命令行工具中。

| 传统工具   | 主要职责          | uv 对应功能           |
| ---------- | ----------------- | --------------------- |
| pip        | 安装依赖          | uv pip / uv add       |
| pip-tools  | 依赖版本编译      | uv pip compile        |
| virtualenv | 创建虚拟环境      | uv venv               |
| pyenv      | Python 版本管理   | uv python             |
| pipx       | 独立安装 CLI 工具 | uv tool               |
| Poetry     | 项目及依赖管理    | uv init/add/lock/sync |
| twine      | 发布 Python 包    | uv publish            |

❗ uv 是统一工具入口，不代表上述工具的所有功能和行为都完全等价。

### 1.2 三层核心定位

1. Python 环境管理：安装 Python 版本、创建虚拟环境、选择解释器、管理环境隔离。

2. Python 依赖管理：安装第三方依赖、解析依赖关系、锁定依赖版本、同步项目环境。

3. Python 项目管理：创建项目、管理项目配置、管理工作区、构建和发布项目、执行 Python 脚本。

### 1.3 uv 不替代什么

| uv 不负责                        | 由谁负责             |
| -------------------------------- | -------------------- |
| 管理 Python Web 服务             | uvicorn / gunicorn   |
| 管理数据库                       | 数据库本身           |
| 管理 Docker 容器                 | Docker               |
| 管理 AI 模型推理                 | 推理框架             |
| 系统级二进制依赖（CUDA/MKL/C++） | Conda / 系统包管理器 |

> uv 管理 Python 依赖，Docker 管理应用运行环境。两者可以配合使用。

## 二、为什么需要 uv

传统 Python 开发的四个问题：

1. 工具分散：pip、virtualenv、pyenv、pipx、Poetry、twine 各管一摊。
2. 依赖管理不完整：pip 原生没有项目级统一锁文件。
3. 环境一致性问题：pyproject.toml 一样，装出来可能不一样。
4. 性能问题：依赖解析和安装慢。

uv 把这些操作整合起来：

```bash
uv init my-project
cd my-project
uv add fastapi sqlalchemy uvicorn
uv run uvicorn main:app --reload
```

uv 负责：管理项目配置 → 解析依赖 → 维护锁文件 → 创建/更新虚拟环境 → 安装依赖 → 在项目环境中执行命令。

**为什么用 Rust**：主要是性能和资源效率。uv 自身不依赖用户预先安装 Python 才能安装（独立二进制），但你的 Python 应用仍然需要 Python 解释器。

## 三、层级关系：uv 在 Python 工具链中的位置

### 3.1 总图

```text
┌─────────────────────────────────────────────────────────────┐
│                     Python 应用运行栈                         │
│                                                             │
│  代码层：FastAPI / SQLAlchemy / LangGraph / 业务代码           │
│     │                                                       │
│  运行层：Python 解释器（uv 托管 / 系统 / pyenv）                │
│     │                                                       │
│  环境层：.venv（隔离的 site-packages + 解释器入口）             │
│     │                                                       │
│  依赖层：uv.lock（锁定整个依赖图）                              │
│     │                                                       │
│  声明层：pyproject.toml（元数据 + 直接依赖 + 构建配置）           │
│     │                                                       │
│  工具层：uv（环境 + 依赖 + 项目 + 工具 + Python 版本管理）        │
│     │                                                       │
│  宿主层：操作系统 / Docker / CI 运行时                          │
└─────────────────────────────────────────────────────────────┘
```

### 3.2 五大能力域

| 能力域      | 核心命令                                               | 管什么                  | 作用范围            |
| ----------- | ------------------------------------------------------ | ----------------------- | ------------------- |
| Python 版本 | `uv python  install/list/pin/find/uninstall`           | 解释器本身              | 机器级 / 项目级提示 |
| 项目依赖    | `uv  init/add/remove/sync/lock/run/tree/build/publish` | 项目 + 依赖 + 锁 + 环境 | 项目级              |
| 全局工具    | `uvx / uv tool install/uninstall/list`                 | 独立 CLI 工具           | 用户级（全局）      |
| pip 兼容    | `uv venv /    uv pip install/freeze/compile/sync`      | 手动环境与包            | 当前环境            |
| 实用工具    | `uv cache clean/prune/dir、     uv self update`        | uv 自身状态             | 机器级              |

### 3.3 三个关键文件

```text
pyproject.toml  项目配置与依赖声明（我要什么）【git✅】
     │ 依赖解析（uv lock / uv add）
     ▼
uv.lock        依赖版本锁定（最终用什么）【git✅】
     │ uv sync
     ▼
.venv/         隔离运行环境（装到哪里）【git❌】
     │ uv run
     ▼
Python 应用运行
```

- `.venv 的机制`
  1. 创建虚拟环境时，uv 在 `.venv` 放**指向解释器的链接/配置**，而非整个复制解释器；启动的是外部解释器，但它被告知「优先看 `.venv` 里的 `site-packages`」。
  2. `.venv` 的本质 = **一个环境配置**：让借来的解释器运行时优先从 `.venv/lib/python3.x/site-packages/`. 找依赖（隔离区），并通过 `.path`/可编辑安装把**项目源码目录**加入 `sys.path`。被「隔离和定向」的是**包查找路径**，不是复制或链接的解释器/代码本身。
  3. 两种代码进入方式：
     - 普通安装 `pip install .`：把源码**复制**进 site-packages，改源码不重装不生效（适合部署/发布）。
     - 可编辑安装 `pip install -e .`：只放「指向源码目录」的标记，改代码**立即生效**（开发常用）。uv 对当前项目默认即为可编辑安装。

- 🔒 Git 铁律：uv.lock 提交（团队共享的版本依据）；.venv 不提交（每人本机的运行环境）。

uv 负责**准备**运行环境与依赖；真正执行 FastAPI/LangGraph 代码的仍是 **Python 解释器**。

### 3.4 与周边工具的职责边界

| 工具           | 管什么                                                            | 不管什么                          |
| -------------- | ----------------------------------------------------------------- | --------------------------------- |
| uv             | Python 版本、虚拟环境、依赖解析/锁定/同步、项目构建发布、CLI 工具 | Web 服务、数据库、Docker、AI 推理 |
| uvicorn        | 运行 ASGI Web 应用                                                | 依赖管理、环境管理                |
| Ruff           | Lint + 格式化                                                     | 类型检查、包管理                  |
| mypy / pyright | 静态类型检查                                                      | 运行、打包                        |
| Docker         | 应用运行环境（OS 级隔离）                                         | Python 依赖解析（通常交给 uv）    |
| Conda          | 系统级二进制依赖（CUDA/MKL/C++）                                  | 轻量 Python 项目日常管理          |

---

## 四、工作原理

### 4.1 依赖安装流程

以 `uv add fastapi` 为例，背后大致发生：

1. 读取项目配置：读`pyproject.toml`，确定 Python 版本与已有依赖。
2. 依赖解析：确定 FastAPI 及其间接依赖的版本，处理冲突。
   - 极速、异步地获取元数据（不下载完整包）

3. 更新锁文件：解析结果写入 `uv.lock`。
4. 下载依赖：从 PyPI/配置的索引下载。
5. 复用全局缓存：本地已有则尽量复用，避免重复下载/构建。
6. 同步虚拟环境：把依赖装进 `.venv`。

### 4.2 依赖解析 vs 依赖同步

| 概念                        | 解决什么问题                                   | 对应命令         |
| --------------------------- | ---------------------------------------------- | ---------------- |
| 依赖解析（Resolution）      | A 需要 B>=2.0，C 需要 B<3.0，B 装什么版本？    | uv lock / uv add |
| 依赖同步（Synchronization） | 锁文件要求装什么？环境实际装了什么？如何一致？ | uv sync          |

### 4.3 为什么快

| 技术         | 作用                   |
| ------------ | ---------------------- |
| Rust 实现    | 减少工具自身运行开销   |
| 并发下载     | 提高网络下载效率       |
| 全局缓存     | 避免重复下载和重复构建 |
| 依赖解析优化 | 提高版本求解效率       |
| 安装优化     | 减少文件复制等操作开销 |

缓存复用 ≠ 共用环境：每个项目仍有独立 .venv；
uv 依据 OS/文件系统，用**硬链接、克隆或复制**把缓存落到各项目，既省空间又保持隔离。

### 4.4 Build Isolation 与运行环境

- Build Isolation：装 sdist 包时，构建阶段用**临时干净环境**装 `build-system.requires`。

- Runtime Environment：项目运行时用的 `.venv`。

两者依赖版本可能不一致，编译扩展（Cython/CUDA 相关）时容易出问题——这就是 `extra-build-dependencies` 和 `no-build-isolation-package` 存在的原因。

> 装别人的包：隔离环境里读对方的 `build-system.requires`。
> 发自己的包：隔离环境里读你项目的 `build-system.requires`。

## 五、核心命令速查

### 5.1 Python 版本管理

| 命令                     | 管什么                                   | 例子                  |
| ------------------------ | ---------------------------------------- | --------------------- |
| uv python install 3.12   | 下载安装某个 Python 版本                 | 本机没有 3.12，先装上 |
| uv python pin 3.12       | 固定项目默认版本，写入 `.python-version` | 让项目默认用 3.12     |
| uv venv --python 3.12    | 创建虚拟环境并指定解释器                 | 只管“这一次”          |
| uv python list           | 查看可用和已安装版本                     | —                     |
| uv python find           | 查找已安装版本                           | —                     |
| uv python uninstall 3.12 | 卸载版本                                 | —                     |

- 三者区别：
  1. uv python install：把解释器装到机器上。

  2. uv venv --python：为某个环境选用哪个解释器（这一次）。

  3. uv python pin：给项目贴标签，声明默认用哪个版本（以后），产生 .python-version。

  .python-version 是版本选择提示，不等于虚拟环境，也不等于依赖锁文件。

### 5.2 项目管理与依赖

| 命令                     | 作用                           |
| ------------------------ | ------------------------------ |
| uv init my-project       | 创建新项目                     |
| uv init --lib my-lib     | 创建库项目                     |
| uv add fastapi           | 添加依赖（改声明 + 锁 + 环境） |
| uv add --dev pytest ruff | 添加开发依赖                   |
| uv add --group lint ruff | 添加到指定依赖组               |
| uv remove fastapi        | 移除依赖                       |
| uv sync                  | 同步环境（允许更新锁文件）     |
| uv sync --locked         | 要求锁文件最新，否则报错       |
| uv lock                  | 只解析并更新锁文件             |
| uv run uvicorn main:app  | 在项目环境中运行命令           |
| uv tree                  | 查看依赖树                     |
| uv build                 | 构建分发包                     |
| uv publish               | 发布到包索引                   |

### 5.3 全局工具

| 命令                   | 行为                           |
| ---------------------- | ------------------------------ |
| uvx ruff check .       | 临时环境运行工具，用完即弃     |
| uv tool install ruff   | 安装到用户级工具环境，全局可用 |
| uv tool uninstall ruff | 卸载工具                       |
| uv tool list           | 列出已安装工具                 |
| uv tool dir            | 显示工具目录路径               |

> uv tool install 是用户级全局安装（类似 npm install -g），装进 uv 独立工具环境，不污染任何项目。

### 5.4 pip 兼容模式

| 命令                               | 替代                     |
| ---------------------------------- | ------------------------ |
| uv venv                            | venv / virtualenv        |
| uv pip install                     | pip install              |
| uv pip freeze                      | pip freeze               |
| uv pip list                        | pip list                 |
| uv pip uninstall                   | pip uninstall            |
| uv pip compile                     | pip-tools                |
| uv pip sync                        | pip-tools                |
| uv pip install -r requirements.txt | 从 requirements.txt 安装 |

> 适合逐步迁移旧项目，不作为正式项目日常命令。

### 5.5 实用工具

| 命令           | 作用                   |
| -------------- | ---------------------- |
| uv cache clean | 删除缓存条目           |
| uv cache prune | 删除过期缓存           |
| uv cache dir   | 显示缓存目录           |
| uv python dir  | 显示已安装 Python 路径 |
| uv self update | 更新 uv 自身           |

---

## 六、项目配置：pyproject.toml 解读

### 6.1 三大配置块

配置围绕三问：是什么 / 如何安装 / 如何运行。三大命名空间要分清：

| 配置块           | 所属层级          | 作用                                                            |
| ---------------- | ----------------- | --------------------------------------------------------------- |
| `[project] `     | Python 标准元数据 | 项目名、版本、Python 版本范围、依赖                             |
| `[build-system]` | 构建系统          | 声明用什么构建后端                                              |
| `[tool.uv]`      | uv 扩展配置       | uv 自己的项目行为（package、sources、index、default-groups 等） |

### 6.2 requires-python

```toml
[project]
requires-python = ">=3.12"   # 或 ">=3.11,<3.14"
```

声明支持的版本范围，直接影响依赖解析。

### 6.3 依赖的三种类别

```toml
[project]
dependencies = ["fastapi>=0.115", "sqlalchemy>=2.0"]   # 生产依赖

[dependency-groups] # 开发依赖组
dev = ["pytest>=8.0", "httpx"]
lint = ["ruff>=0.8"]

[project.optional-dependencies] # 可选功能依赖
excel = ["openpyxl"]
plot = ["matplotlib"]
```

| 类别         | 配置位置                          | 用途           | 同步控制                                          |
| ------------ | --------------------------------- | -------------- | ------------------------------------------------- |
| 生产依赖     | `[project.dependencies]`          | 运行必需       | 默认安装                                          |
| 开发依赖组   | `[dependency-groups]`             | 开发/测试/lint | `uv sync --group` / `--only-group` / `--no-group` |
| 可选功能依赖 | `[project.optional-dependencies]` | 按需启用功能   | `uv sync --extra excel`                           |

`[tool.uv]` 只管 `[dependency-groups]`：

```toml
[tool.uv]
default-groups = ["dev", "lint"]   # 默认同步 dev 和 lint
# default-groups = "all"           # 所有组都默认安装
```

### 6.4 依赖来源 tool.uv.sources

| 来源      | 配置                         | 典型场景                   |
| --------- | ---------------------------- | -------------------------- |
| Index     | `{ index = "pytorch" }`      | PyTorch CPU/GPU 专用索引   |
| Git       | `{ git = "https://..." }`    | 未发布到 PyPI 的 fork/分支 |
| URL       | `{ url = "https://...whl" }` | 直接指向 wheel/源码包      |
| Path      | `{ path = "../my-lib" }`     | 本地开发中的兄弟项目       |
| Workspace | `{ workspace = true }`       | monorepo 内多包协作        |

PyTorch 示例：

```toml
[project]
dependencies = ["torch"]

[tool.uv.sources]
torch = { index = "pytorch" }

[[tool.uv.index]]
name = "pytorch"
url = "https://download.pytorch.org/whl/cpu"
explicit = true
```

三个部分分别表示：项目需要 torch → torch 使用 pytorch 索引 → 定义索引 URL。

explicit = true 表示该索引只用于显式指定的依赖，其他包不会自动从这里解析。

### 6.5 Entry Points（入口点）——三类

```toml
[project.scripts]   # CLI
example-app = "example_app:main"      # 安装后 uv run example-app → example_app.main()

[project.gui-scripts]    # GUI（仅 Windows 行为不同：不弹控制台）
hello = "example:app"

[project.entry-points."example.plugins"]   # 插件注册
a = "example_plugin_a"       # 宿主用 importlib.metadata.entry_points(group=...) 发现
```

对应代码：

```python
# src/example_app/__init__.py
def main() -> None:
    print("Hello from example-app!")
```

执行 `uv run example-app` 即可运行,`example-app` 不是文件名，而是安装项目后注册的命令行入口。

> ❗ 三类入口点都**要求项目声明 Build System**，因为入口点需要随项目构建写入安装包元数据。

### 6.6 build-system

```toml
[build-system] # 负责构建项目的系统
requires = ["uv_build>=0.13.13,<0.14"] # 构建所需依赖
build-backend = "uv_build"  # 真正执行构建的后端
```

常见后端：uv_build（纯 Python）、hatchling/flit-core/pdm-backend、setuptools（传统）、maturin（Rust 扩展）、scikit-build-core（C/C++ 扩展）。

- 有没有 [build-system] 的关键区别：
  1. 没有：uv sync 只装第三方依赖，不构建、不安装当前项目。
  2. 有：uv sync 会调用 Build Backend，构建并安装当前项目。

### 6.7 Build Isolation（构建隔离）

- PyPI 包两种形态：wheel(.whl) 直接解压安装、无构建；sdist(.tar.gz) 需现场构建。
  - 装别人的包：隔离沙盒按该包的 build-system.requires 装构建依赖，保证不受本地环境影响。
  - 发自己的包：python -m build 默认开启隔离，只装你项目声明的构建依赖，保证产物可复现。

- 两种应对方式：
  1. 增补构建依赖（保留隔离）：把缺的依赖追加进隔离沙盒清单。
  2. 禁用构建隔离（拆掉沙盒）：no-build-isolation-package，让目标包直接复用当前 .venv（先装 torch/cython 等，第二阶段无隔离编译目标包）。

### 6.8 Project Packaging（将项目构建成可安装的分发包）

- 通常需要打包：加 CLI 入口、分发给他人、src+test 布局、开发 Library。
- 通常不需要：只写脚本、简单应用、Flat Layout。

tool.uv.package 可覆盖默认行为

```toml
[tool.uv]
package = true    # 强制构建并安装当前项目
package = false   # 强制不构建、不安装
```

- package = true 但无 Build System → uv 退回 setuptools legacy；
- package = false 即使有 Build System → 常规操作忽略（显式 uv build 仍尊重）。

> Build System 是“构建机制的声明”，tool.uv.package 是“uv 是否将当前项目作为包安装的行为控制”。
> Build System（怎么构建）≠ Dependency Manager（uv 管依赖/环境/运行）。

### 6.9 虚拟环境位置

```bash
export UV_PROJECT_ENVIRONMENT=".venv-dev"      # 改到项目下的 .venv-dev
export UV_PROJECT_ENVIRONMENT="/opt/python-env" # 或绝对路径
```

❗若把它指向系统 Python 前缀（如 `/usr/local`），`uv sync` 默认会清理多余包，**可能破坏系统环境**。

`VIRTUAL_ENV` 默认不被项目操作采用，需 `uv sync --active`。

### 6.10 Editable / Conflicts / 平台

- Editable：uv 默认以可编辑方式安装当前项目。
- Conflicts：uv 统一解析 `dependencies`、`optional-dependencies`、`[dependency-groups]`；
  - 版本不兼容则解析失败，可用 `[tool.uv] conflicts` 声明互斥组。

- environments：限定哪些平台参与解析；**required-environments**：要求必须有可用预构建包的平台。

### 6.11 pyproject.toml 完整示例（逐段解读）

```toml
[project]
name = "example-app"
version = "0.1.0"
requires-python = ">=3.11"
dependencies = [
    "fastapi>=0.115",
    "uvicorn[standard]>=0.30",
    "sqlalchemy>=2.0",
    "pydantic>=2.0",
    "torch",          # 项目需要 torch（来源见 tool.uv.sources）
    "my-lib",
]

[project.optional-dependencies]   # 可选功能：按需安装
excel = ["openpyxl"]
plot  = ["matplotlib"]

[dependency-groups]               # 本地开发依赖（PEP 735）
dev   = ["pytest>=8.0", "httpx"]
lint  = ["ruff>=0.8"]
typecheck = ["mypy"]
docs  = ["mkdocs"]

[project.scripts]                 # CLI 入口（需 Build System）
example-app = "example_app:main"

[build-system]                    # 构建系统
requires = ["hatchling"]          # 或 ["uv_build"]
build-backend = "hatchling.build" # 或 "uv_build"

[tool.uv]                         # uv 专属配置
default-groups = ["dev", "lint"]  # 默认同步这两组；也可写 "all"（二选一，不能并存）

[tool.uv.sources]                 # 指定依赖来源
httpx  = { git = "https://github.com/encode/httpx" }
torch  = { index = "pytorch" }
my-lib = { git = "https://github.com/example/my-lib" }

[[tool.uv.index]]                 # 定义索引
name = "pytorch"
url = "https://download.pytorch.org/whl/cpu"
explicit = true                   # 仅显式指定的包从此索引解析

[tool.ruff]
line-length = 100

[tool.pytest.ini_options]
testpaths = ["tests"]
```

- torch 三处配合：dependencies 说「要 torch」→ sources 说「用 pytorch 索引」→ index 定义 URL。
- 依赖来源：
  1. index（指定包索引）
  2. git / url（远程 whl/源码）
  3. path（本地目录或文件）
  4. workspace（工作区内其他项目）。

- uv add httpx 背后五步：写入 pyproject.toml → 默认进 project.dependencies → 生成版本约束 → 更新锁文件 → 同步环境。

| 配置项                     | 所属层级               | 主要作用           |
| -------------------------- | ---------------------- | ------------------ |
| requires-python            | [project]              | Python 版本范围    |
| scripts                    | [project.scripts]      | CLI 入口           |
| gui-scripts                | [project.gui-scripts]  | GUI 入口           |
| entry-points               | [project.entry-points] | 插件注册           |
| build-system               | [build-system]         | 构建系统           |
| package                    | [tool.uv]              | 是否打包安装       |
| UV_PROJECT_ENVIRONMENT     | 环境变量               | 虚拟环境位置       |
| extra-build-dependencies   | [tool.uv]              | 增加构建依赖       |
| no-build-isolation-package | [tool.uv]              | 指定包禁用构建隔离 |
| conflicts                  | [tool.uv]              | 声明互斥依赖       |
| environments               | [tool.uv]              | 限定解析平台       |
| required-environments      | [tool.uv]              | 要求支持特定平台   |

## 七、项目结构：Application vs Library

| 对比         | Application | Library        |
| ------------ | ----------- | -------------- |
| 主要目的     | 运行应用    | 提供可复用功能 |
| 创建方式     | uv init     | uv init --lib  |
| Build System | 默认配置    | 必须配置       |
| 源码组织     | src 布局    | src 布局       |
| 命令入口     | 默认提供    | 不默认提供     |
| 类型标记     | 不默认提供  | 提供 py.typed  |
| 发布到 PyPI  | 可以        | 典型用途       |

典型结构：

```text
my-ai-project/
  ├── .venv/                  # 不提交 Git
  ├── src/
  │   └── my_ai_project/
  │       ├── __init__.py
  │       ├── main.py
  │       ├── api/
  │       ├── services/
  │       ├── models/
  │       └── core/
  ├── tests/
  ├── pyproject.toml          # 提交 Git
  ├── uv.lock                 # 提交 Git
  ├── .python-version
  ├── README.md
  └── .gitignore
```

- 推荐：
  1. 正式项目优先使用 Build System + src 布局。
  2. 即使使用了 `[build-system]`，也不代表每次部署都要先 `uv build`；
  3. `uv sync` 可以直接根据"项目配置"安装当前项目。

## 八、决策树

### 8.1 uv add vs uv pip install

```text
你在做正式项目吗？
  ├─ 是 → 用 uv add（改 pyproject.toml + 锁文件 + 环境）
  │        └─ 开发依赖用 uv add --dev
  │
  └─ 否（临时脚本 / 迁移旧项目 / 高级控制）
           → 用 uv pip install（只动当前环境）
                └─ 旧项目迁移：uv venv → uv pip install -r requirements.txt
                   → 逐步替换为 uv add
```

### 8.2 uv sync 的变体

```text
场景？
  ├─ 本地开发 → uv sync（允许更新锁文件）
  │
  ├─ CI/CD 构建 → uv sync --locked（断言锁文件新鲜，过期就报错）
  │
  ├─ 生产启动 → uv run --no-sync（环境已就绪，不再同步）
  │
  └─ 极端确定性 → uv sync --frozen（不检查，照锁文件装）
```

| 命令             | 行为                                           | 适用场景        |
| ---------------- | ---------------------------------------------- | --------------- |
| uv sync          | 锁文件与pyproject.toml不一致，会重新解析并更新 | 本地开发        |
| uv sync --locked | 要求锁文件与pyproject.toml完全一致，否则报错   | CI/CD、生产构建 |
| uv sync --frozen | 不检查锁文件是否最新，直接按现有锁文件安装     | 极端追求确定性  |

> --locked 是“断言锁文件与pyproject.toml完全一致”，--frozen 是“不管新不新鲜，照锁文件装”。

### 8.3 是否需要 build-system

```text
项目组织方式？
  ├─ 源码在根目录、Flat Layout、简单脚本/应用
  │    → 可以不加 [build-system]
  │    → 部署用 uv sync --no-install-project + uv run
  │
  └─ src 布局、要 import 项目包、要发布/构建 wheel
       → 加 [build-system]（推荐 uv_build 或 hatchling）
       → 部署用 uv sync（会构建并安装当前项目）
```

### 8.4 uvx vs uv tool install

```text
这个 CLI 工具你用得多频繁？
  ├─ 偶尔一次 / 想用最新版 → uvx（临时环境，用完即弃）
  └─ 每天用 / 其他脚本依赖它 → uv tool install（持久工具环境，全局命令）
```

### 8.5 uv vs Conda

```text
依赖里有复杂的系统级二进制吗？
  ├─ 有（CUDA / MKL / BLAS / C++ 扩展链）→ Conda 更稳
  └─ 没有（纯 Python 包为主：FastAPI、SQLAlchemy、LangGraph、NumPy、Pandas）
       → uv 足够，且更快、锁文件更可复现
```

## 十、推荐工作流

### 10.1 本地开发

```bash
# == 安装 uv ===
curl -LsSf https://astral.sh/uv/install.sh | sh
# macOS / Linux
curl -LsSf https://astral.sh/uv/install.sh | sh
# Windows (PowerShell)
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
# 备选：brew install uv / winget install uv / pipx install uv
uv --version   # 验证

# == 创建项目 ===
uv init my-project
cd my-project
uv python pin 3.12

# == 加依赖 ===
uv add fastapi sqlalchemy uvicorn
uv add --dev pytest mypy ruff

# 配置 pyproject.toml（ruff、mypy 等）

# == 同步环境 ===
uv sync

# == 开发与检查 ===
uv run uvicorn main:app --reload
uv run ruff check .
uv run ruff format .
uv run mypy src
uv run pytest

# == 提交 ===
git add pyproject.toml uv.lock
```

### 10.2 CI / Docker 构建

`uv sync --locked --no-dev`

- `--locked`：确保锁文件 与 pyproject.toml 一致。
- `--no-dev`：不安装开发依赖。

### 10.3 生产启动

`uv run --no-sync uvicorn app.main:app --host 0.0.0.0 --port 8000`

- `--no-sync`：启动时不再尝试同步环境。
  - 防止开发依赖被“悄悄”装回来。
  - 避免运行时的网络请求与延迟。
  - 确保环境的“不可变性”。

> 核心思想：**依赖安装和应用启动分离**。构建阶段把环境准备到“完美”，启动阶段只负责跑代码。

## 十一、常见坑清单

| #   | 坑                                                           | 正确做法                                                                              |
| --- | ------------------------------------------------------------ | ------------------------------------------------------------------------------------- |
| 1   | 把 `.venv` 提交到 Git                                        | `.gitignore` 加 `.venv/ `                                                             |
| 2   | 正式项目用 `uv pip install` 代替 `uv add `                   | 用 `uv add`，改声明 + 锁 + 环境                                                       |
| 3   | CI 里用裸 `uv sync`                                          | 用 `uv sync --locked`，锁文件过期就报错                                               |
| 4   | 生产启动用`uv run` 不带 `--no-sync `                         | 用 `uv run --no-sync`，环境已就绪                                                     |
| 5   | 以为 `uv sync --no-dev` 后 `uv run` 不会装回开发依赖         | `uv run` 默认会同步；生产用 `--no-sync`                                               |
| 6   | 以为 `.python-version`会锁依赖                               | 它只是版本选择提示；锁依赖靠 `uv.lock`                                                |
| 7   | 以为`uv python install` 会创建虚拟环境                       | 它只装解释器；建环境用 `uv venv`                                                      |
| 8   | src 布局不加 `[build-system]` 就 `uv run `                   | 要么加 [build-system]，要么设 `PYTHONPATH=src` 或 `--no-install-project` 配合路径处理 |
| 9   | `tool.uv.package = true `但没 `[build-system]`               | uv 会回退 setuptools legacy，建议显式声明构建后端                                     |
| 10  | 用 `uv tool install` 装项目依赖                              | 项目依赖用 `uv add`；`uv tool install`只装 CLI 工具                                   |
| 11  | 以为 `uvx` 和 `uv tool install` 一样                         | `uvx` 临时，`uv tool install` 持久全局                                                |
| 12  | 把 `uv.lock` 加进 `.gitignore `                              | `uv.lock` 必须提交，团队共享依赖版本依据                                              |
| 13  | 在 `UV_PROJECT_ENVIRONMENT` 指向系统 Python 前缀时 `uv sync` | 可能清理系统环境多余包，破坏系统 Python                                               |
| 14  | 以为 `VIRTUAL_ENV `会自动被 uv 采用                          | 默认不采用，需 `uv sync --active`                                                     |
| 15  | 复杂 CUDA/MKL 依赖硬用 uv                                    | 系统级二进制依赖考虑 Conda 或 Docker 基础镜像                                         |

## 12. 总结

### 12.1 三组易混关系

- Build System / Packaging / tool.uv.package：怎么构建 / 构建成可安装包 / uv 是否把当前项目装进环境。
- Build Isolation / Runtime Environment：包构建时用什么环境 / 项目运行时用什么环境；两者版本不一致会导致编译扩展不兼容。
- environments / required-environments：哪些平台参与解析 / 哪些平台必须有可用预构建包。
- uv add / uv pip install / uv tool install：改项目声明+锁+环境 / 只装当前环境（类 pip）/ 装全局 CLI 工具。

### 一句话总结

- uv 解决的是 Python 项目「解释器 → 虚拟环境 → 依赖解析 → 依赖锁定 → 运行同步」这一整套基础设施；

1. uv 作为 Python 项目管理工具，
2. FastAPI 作为 Web 后端框架，
3. SQLAlchemy 作为 ORM，
4. LangGraph 作为 Agent 编排框架，
5. Docker 作为部署容器

各司其职，uv 负责把 Python 侧的“环境与依赖”这一层做到可复现、可协作、可生产。

> 下一步建议：深入学习 uv 的 Dependencies 细节，重点理解 `dependencies`、`dependency-groups`、`optional-dependencies`、``workspace` 四者的区别与组合用法。
