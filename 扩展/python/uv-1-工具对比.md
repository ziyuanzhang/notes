# uv-1-工具对比

如果把 Python 开发环境看成一套完整的基础设施，那么：

- Python：编程语言及解释器。
- uv：Python 开发环境和依赖管理工具。
- pyproject.toml：项目配置与依赖声明。
- uv.lock：依赖版本锁定文件。
- .venv：项目隔离运行环境。
- FastAPI、SQLAlchemy、LangGraph：项目实际使用的第三方库。

## 一、概念理解：uv 到底是什么？

### 1.1 定义

uv 是使用 Rust 编写的 Python 包管理和项目管理工具。

它的目标是把原来分散在不同工具中的功能整合到一个命令行工具中。

| 传统工具   | 主要职责          | uv 对应功能                 |
| ---------- | ----------------- | --------------------------- |
| pip        | 安装依赖          | uv pip / uv add             |
| pip-tools  | 依赖版本编译      | uv pip compile              |
| virtualenv | 创建虚拟环境      | uv venv                     |
| pyenv      | Python 版本管理   | uv python                   |
| pipx       | 独立安装 CLI 工具 | uv tool                     |
| Poetry     | 项目及依赖管理    | uv init / add / lock / sync |
| twine      | 发布 Python 包    | uv publish                  |

❗uv 是统一工具入口，不代表上述工具的所有功能和行为都完全等价。

### 1.2 理解 uv 的三个核心定位

1. 第一层：Python 环境管理
   - 安装 Python 版本
   - 创建虚拟环境
   - 选择解释器
   - 管理环境隔离

2. 第二层：Python 依赖管理
   - 安装第三方依赖
   - 解析依赖关系
   - 锁定依赖版本
   - 同步项目环境

3. 第三层：Python 项目管理
   - 创建项目
   - 管理项目配置
   - 管理工作区
   - 构建和发布项目
   - 执行 Python 脚本

## 七、对比：uv、pip、Poetry、Conda

### 7.1 uv vs pip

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

❗新项目直接用 uv；旧项目可以使用 uv pip 逐步迁移。

uv 并没有让 pip 和 venv 失去价值。它实际上整合了 Python 项目开发中多个工具的职责。

### 7.2 uv vs Conda

| 比较                 | uv             | Conda        |
| -------------------- | -------------- | ------------ |
| Python 包管理        | 强             | 强           |
| Python 版本管理      | 支持           | 支持         |
| 非 Python 二进制依赖 | 不是主要目标   | 支持         |
| C/C++ 库管理         | 有限           | 支持         |
| CUDA 环境管理        | 不是主要职责   | 可管理相关包 |
| 科学计算环境         | 支持 Python 包 | 生态成熟     |

如果你需要管理：

- NumPy
- Pandas
- FastAPI
- LangGraph

uv 通常足够。

但如果涉及复杂的 CUDA、MKL、系统级 C/C++ 依赖，Conda 可能更合适。
