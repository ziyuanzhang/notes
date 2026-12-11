# uv 支持两种基本项目模板

1. Application（应用程序）【默认】

   面向最终用户，重点是运行和提供服务。
   - 典型场景：
     - FastAPI 后端服务
     - 命令行工具
     - 自动化脚本
     - AI Agent 应用
   * 创建命令：uv init my-app

2. Library（库）

   面向其他 Python 项目，重点是提供可复用的功能。
   - 典型场景：
     - 自己开发的通用工具库
     - 数据处理 SDK
     - 企业内部 Python SDK
     - 可发布到 PyPI 的组件
   * 创建命令：uv init --lib my-lib

| 对比         | Application | Library        |
| ------------ | ----------- | -------------- |
| 主要目的     | 运行应用    | 提供可复用功能 |
| 默认创建方式 | uv init     | uv init --lib  |
| Build System | 默认配置    | 必须配置       |
| 源码组织     | src 布局    | src 布局       |
| 命令入口     | 默认提供    | 不默认提供     |
| 类型标记     | 不默认提供  | 提供 py.typed  |
| 发布到 PyPI  | 可以        | 典型用途       |

注意：Application 同样可以打包和分发，Library 同样可以执行。区别在于默认模板和项目定位。

## 一、pyproject.toml 中的 [build-system]（构建系统）

Build System（构建系统）负责将 Python 项目构建成可以安装、分发的产物。

```text
   Python 源代码
        │
        ▼
   Build System
        │
        ▼
   构建 Wheel 文件
        │
        ▼
   其他 Python 环境安装
```

- 常见构建后端：
  - Build Backend: 主要用途
  - uv_build: 纯 Python 项目
  - hatchling: 通用 Python 项目
  - flit-core: Python 包
  - pdm-backend: Python 包
  - setuptools: 传统 Python 打包
  - maturin: Rust 扩展模块
  - scikit-build-core: C/C++ 等扩展模块

## 二、demo

```toml
[build-system]
requires = ["uv_build>=0.13.13,<0.14"] # 安装构建工具
build-backend = "uv_build" # 指定构建工具的入口
```

- 涉及两个概念：
  1. requires：构建项目所需要的构建依赖。
  2. build-backend：真正执行构建工作的后端。

### 2.1 Build System 不等于 Dependency Manager

1. uv 负责项目依赖管理、环境管理和运行管理；
2. 构建后端负责项目构建。

## 三、是否必须 配置【build-system】构建 -- 不是必然

### 3.1 方式 A：不经过 Build System，直接部署源码

源代码直接放在 项目根目录下，没有 [build-system]；

线上服务器执行：

```bash
uv sync --locked --no-install-project

uv run --no-sync uvicorn main:app --host 0.0.0.0 --port 8000`
```

就可以启动服务。

- 这里：
  - uv sync 安装第三方依赖。
  - --no-install-project 不安装当前项目本身。
  - uv run 执行 Python 程序。

### 3.2 方式 B：经过 Build System，安装当前项目

项目源代码放在src文件下，必须[build-system]；
线上执行：

```bash
uv sync --locked
uv run uvicorn my_api.main:app --host 0.0.0.0 --port 8000
```

- 此时：
  1. uv 安装第三方依赖。
  2. uv 调用"构建后端"构建当前项目。
  3. 当前项目安装到虚拟环境。
  4. Python 可以通过包名导入项目模块。
  5. 启动 FastAPI。

### 3.2 两种方式的本质区别

| 对比             | 不使用 Build System      | 使用 Build System  |
| ---------------- | ------------------------ | ------------------ |
| 安装第三方依赖   | 可以                     | 可以               |
| 创建虚拟环境     | 可以                     | 可以               |
| 运行 Python 文件 | 可以                     | 可以               |
| 导入项目模块     | 可以，取决于路径         | 可以，通过安装的包 |
| 安装当前项目     | 不安装                   | 安装               |
| 构建 Wheel       | 不支持当前项目的常规构建 | 支持               |
| 发布 Python 包   | 不适用常规包发布         | 支持               |
| 生产部署         | 可以                     | 可以               |

### 3.4 为什么线上项目有时需要 Build System？

关键在于项目的组织方式。

```bash
src/
└── my_api/
    ├── main.py
    ├── services/
    └── models/
```

- 如果没有安装当前项目，Python 默认不一定能找到 src/my_api。

  你需要额外处理模块搜索路径，例如：`PYTHONPATH=src uvicorn my_api.main:app`
  或者：`uv run --directory src uvicorn my_api.main:app`

- 而使用 Build System 安装当前项目后，Python 就能正常通过 my_api 导入。

  `uv run uvicorn my_api.main:app --host 0.0.0.0 --port 8000`

- 所以 Build System 的价值之一是：
  **让项目成为一个规范安装的 Python 包，而不需要依赖特定的源码目录或 PYTHONPATH 配置**

### 3.5 那么应该如何选择？

推荐: 使用 Build System + src 布局。

即使使用了 `[build-system]`，也不代表每次部署都必须先执行 uv build 生成 Wheel。

uv sync 可以直接根据项目配置安装当前项目。

## 四、层级关系

```bash
                       uv init
                     项目初始化入口
                        ↓
    ┌───────────────────┴───────────────┐
    ↓                                   ↓
Application                          Library
 应用程序                              可复用库
 默认模板                               --lib
    │                                   │
    └─────────────────┬─────────────────┘
                      ↓
    ┌────────────────────────────────────┐
    │         项目结构与构建配置            │
    │                                    │
    │     src 布局         Build System   │
    │  组织 Python 源码     定义构建方式     │
    │                                    │
    └─────────────────┬──────────────────┘
                      ↓
    ┌─────────────────┴─────────────────┐
    ↓                                   ↓
  uv run                            uv build
  执行项目                           构建分发产物
```

- 区分三个不同层次：
  1. uv init：负责创建项目。
  2. Build System：负责定义如何构建项目。
  3. uv run：负责在项目环境中运行程序。
