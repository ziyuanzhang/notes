# uv-5-项目配置

## 一、概念理解

- uv 的项目配置主要围绕三个问题：
  1. 项目是什么？ —— 项目元数据、Python 版本、入口点。
  2. 项目如何安装？ —— 是否打包、构建后端、可编辑安装。
  3. 项目如何运行？ —— 虚拟环境、依赖构建、平台兼容性。

<img src='./img/uv项目配置体系.png' alt='uv项目配置体系' width=800 />

- 需要特别区分：
  - [project]：Python 项目标准元数据。
  - [build-system]：声明项目使用什么构建系统。
  - [tool.uv]：uv 自己的项目行为配置。

## 二、为什么需要

项目配置实际上是在描述：**项目的兼容范围、安装方式、构建规则以及运行环境。**

## 三、层级关系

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

❗ pyproject.toml 是配置文件，里面同时包含 Python Packaging 标准定义和 uv 扩展配置。

## 四、工作原理

### 4.1 Python version requirement：Python 版本约束

```toml
[project]
requires-python = ">=3.12"
# requires-python = ">=3.11,<3.14"
# 意味着项目声明支持 Python 3.11、3.12、3.13，不支持 3.14 及以上版本。
```

### 4.2 Entry points：入口点

入口点不是普通的 Python 函数调用，而是安装包向外部声明自己提供了哪些可调用接口。

- 文档分为三类：
  1. Command-line interfaces（CLI）

     ```toml
     [project.scripts]
     hello = "example:hello"
     ```

     安装后可以执行：`uv run hello`, 相当于创建一个命令，将其映射到 example 模块中的 hello 函数。

  2. Graphical user interfaces（GUI）

     ```toml
     [project.gui-scripts]
     hello = "example:app"
     ```

     与 CLI 的区别主要体现在 Windows：GUI 入口会被包装成不需要控制台窗口的 GUI 可执行程序。

     macOS、Linux 上两者行为相同。

  3. Plugin entry points（插件入口）

     ```toml
     [project.entry-points.'example.plugins']
     a = "example_plugin_a"
     ```

     插件宿主可以通过标准库发现插件：

     ```python
     from importlib.metadata import entry_points

     for plugin in entry_points(group="example.plugins"):
         plugin.load()
     ```

     - 这里需要理解两个角色：
       - 插件开发者：通过 project.entry-points 注册插件。
       - 插件宿主：通过 importlib.metadata.entry_points() 发现插件。

     example.plugins 是插件组名称，可以自定义。文档建议使用命名空间，避免不同项目发生冲突。

* ❗重要限制：这三种入口点配置 都要求项目定义 Build System。

  因为入口点需要随着项目被构建、安装，写入安装包的元数据中。仅仅在 pyproject.toml 写了入口配置，并不意味着 Python 环境就能发现它。

### 4.3 Build systems：构建系统

| 概念          | 含义                       |
| ------------- | -------------------------- |
| Build System  | 负责构建项目的系统         |
| Build Backend | 真正执行构建操作的后端     |
| Packaging     | 将项目构建成可安装的分发包 |

```toml
[build-system]
requires = ["uv_build>=0.9.0,<0.10.0"] # 构建所需依赖
build-backend = "uv_build" # 真正负责构建的后端
```

### 4.4

### 4.5

### 4.6

### 4.7

### 4.8

### 4.9

### 4.10

### 4.11

### 4.12
