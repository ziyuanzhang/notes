# docker

<img src="./img/Docker_0_知识体系总览.png" alt="Docker_知识体系总览" width=800>

## 目录

- [第一部分：Docker 基础认知](#第一部分docker-基础认知)
- [第二部分：Docker 核心架构](#第二部分docker-核心架构)
  1. Docker Client 、Docker Daemon、containerd 、runc、Registry、Docker Desktop

- [第三部分：Docker 核心对象](#第三部分docker-核心对象)
  1. Image、Container、Network、Volume、Dockerfile、Compose

- [第四部分：Dockerfile 与镜像构建](#第四部分dockerfile-与镜像构建)
- [第五部分：容器运行与生命周期](#第五部分容器运行与生命周期)
- [第六部分：Docker Compose](#第六部分docker-compose)
  1. 顶级元素：services、volumes、networks、configs、secrets、name（项目名称）、include、extensions；
  2. services 常见配置：image、build、container_name、ports、expose、environment、env_file、volumes、networks、depends_on、restart、command、entrypoint、healthcheck、deploy、resources；

- [第七部分：Docker 底层原理](#第七部分docker-底层原理)
- [第八部分：生产环境实践](#第八部分生产环境实践)
- [总结](#总结)
- [附录 A. Docker 常用命令体系](#附录-b-镜像下载失败与故障排查)
- [附录 B. 镜像下载失败与故障排查](#附录-b-镜像下载失败与故障排查)
- [附录 C. 启动](#附录-c-启动)

## 第一部分：Docker 基础认知

### 1.1. Docker 是什么？

Docker 是一种容器化平台，用于构建、分发和运行应用程序。

它通过容器技术，将应用程序及其运行依赖封装起来，使应用能够在不同环境中保持相对一致的运行方式。

核心价值：

- 环境一致性：减少开发、测试、生产环境差异。
- 应用隔离：不同容器拥有相对独立的运行环境。
- 快速部署：通过镜像快速创建容器。
- 资源利用率：多个容器共享宿主机操作系统内核。
- 易于扩展：可以快速创建多个应用实例。

### 1.2. Docker 与虚拟机的区别

| 对比         | 虚拟机       | Docker 容器    |
| ------------ | ------------ | -------------- |
| 隔离层级     | 硬件虚拟化   | 操作系统级隔离 |
| 操作系统内核 | 各自独立     | 共享内核       |
| 启动速度     | 通常较慢     | 通常较快       |
| 资源占用     | 相对较高     | 相对较低       |
| 隔离强度     | 通常更强     | 依赖内核及配置 |
| 适用场景     | 完整 OS 隔离 | 应用部署与运行 |

❗注意：Docker 容器并不是一个完整的虚拟机。Linux 容器不能直接运行需要不同内核的操作系统。

---

## 第二部分：Docker 核心架构

Docker 采用 Client-Server 架构。

<img src="./img/Docker_2.1_整体架构.jpeg" alt="Docker_整体架构" width=800 />

<img src="./img/Docker_2.2_架构示意图.png" alt="架构示意图" width=800 />

主要组成：

| 组件           | 职责                       | 层级       |
| -------------- | -------------------------- | ---------- |
| Docker Client  | 接收用户命令               | 交互层     |
| Docker Daemon  | 管理 Docker 对象           | 管理层     |
| containerd     | 管理容器生命周期           | 运行管理层 |
| runc           | 创建和运行 OCI 容器        | 运行时层   |
| Registry       | 存储和分发镜像             | 分发层     |
| Docker Desktop | macOS/Windows 桌面运行环境 | 平台层     |

containerd 是“调度员”，负责准备材料（拉镜像、解压 rootfs、生成配置）、安排顺序、管理状态；
runc 是“施工队”，拿到材料后真正动手把容器进程创建出来。
containerd 可以管理成百上千个 runc 实例4。

调用链路（以 Kubernetes 为例）：
kubelet → containerd（via CRI）→ runc → Linux 内核（namespaces/cgroups）→ 容器进程

### 2.1 Docker Client

Docker 客户端：是用户与 Docker 系统交互的入口， 通过 “Docker API” 与 Docker Daemon 通信。

通信方式：

- Linux：Unix Socket，常见路径 /var/run/docker.sock。
- Windows/macOS：可以通过 Docker Desktop 提供的连接方式。
- 远程 Docker：通过网络连接 Docker API。

### 2.2 Docker Daemon

Docker Daemon 是 Docker 的后台管理进程，通常为 dockerd。

主要职责：

1. 监听 Docker API 请求。
2. 管理镜像。
3. 创建和管理容器。
4. 管理网络。
5. 管理卷。
6. 管理 Docker 服务。

```text
Docker CLI
    │
    │ Docker API
    ▼
  dockerd
    │
    ▼
 containerd
    │
    ▼
   runc
    │
    ▼
Linux Kernel
```

- dockerd：负责 Docker 对象和整体管理。
- containerd：负责容器生命周期管理、镜像传输和存储等。
- runc：负责'根据 OCI 规范'创建容器运行环境。
- Linux Kernel：提供 Namespace、Cgroups 等底层能力。

### 2.3 Docker Desktop

Docker Desktop 是 macOS 和 Windows 上的 Docker 桌面开发平台。

```text
macOS
  │
  ▼
Docker Desktop
  │
  ▼
Linux 虚拟机
  ├── Docker Engine
  ├── dockerd
  ├── containerd
  └── runc
       │
       ▼
    Containers
```

重要区别：

- macOS 本身不是 Linux 内核。
- Docker 容器使用 Linux 内核能力。
- Docker Desktop 通过 Linux 虚拟机运行 Linux 容器。

1. Windows 也有自己的运行机制，通常通过 WSL2 或 Hyper-V 后端。

   使用 Docker Desktop 的 WSL2 后端时，通常不需要用户手动安装 Ubuntu 发行版。

```text
用户在 Windows/macOS 终端执行 docker run
    ↓
本地 Docker Client（客户端，封装 API 请求）
    ↓ （命名管道 / Socket 转发）
Docker Desktop 代理层（跨系统通信）
    ↓
Linux 虚拟机内部的 dockerd（服务端）
    ↓
containerd（管理容器生命周期）
    ↓
runc（调用 Linux 内核 Namespace/Cgroups 创建容器）
    ↓
容器进程运行
```

### 2.4 Docker Registry

Registry 是镜像仓库，用于存储、管理和分发 Docker 镜像。

常见仓库：

- Docker Hub：公共镜像仓库。
- GHCR：GitHub Container Registry。
- 阿里云容器镜像服务。
- Harbor：可以自建的企业级镜像仓库。
- 私有 Docker Registry。

| 概念       | 含义                     |
| ---------- | ------------------------ |
| Registry   | 镜像仓库服务             |
| Repository | 镜像仓库中的具体镜像项目 |
| Image      | 镜像本身                 |
| Tag        | 镜像版本标签             |
| Digest     | 镜像内容的摘要标识       |

- 例： `docker pull nginx:1.27`
  - nginx：Repository。
  - 1.27：Tag。

- 这里的 nginx为什么是 镜像项目，而不是 镜像本身

  在 Docker 的层级体系中，nginx 只是一个名字，它下面包含了成百上千个不同版本、不同架构的镜像。
  只有当 nginx 加上具体的 Tag（如 1.27）或 Digest 时，它才指向一个具体的 Image

---

## 第三部分：Docker 核心对象

核心对象及其关系

| 核心对象   | 作用               | 生命周期                 |
| ---------- | ------------------ | ------------------------ |
| Image      | 创建容器的只读模板 | 独立存在                 |
| Container  | 镜像的运行实例     | 可创建、启动、停止、删除 |
| Network    | 容器之间的网络通信 | 独立管理                 |
| Volume     | 容器数据持久化     | 独立于容器               |
| Dockerfile | 定义镜像构建过程   | 源代码文件               |
| Compose    | 定义多服务应用     | 项目配置                 |

<img src="./img/Docker_3_核心对象及其关系.jpeg" alt="Docker_3_核心对象及其关系" width=800 />

### 3.1 Image：镜像

镜像是一个只读模板，包含运行应用程序所需要的文件和配置。

```text
python:3.12-slim
  ├── Linux 用户空间文件
  ├── Python 解释器
  ├── 系统依赖
  └── 默认环境配置
```

镜像具有分层结构。

- 同一镜像可以创建多个容器：多个容器可以独立运行，互不直接共享容器可写层。

### 3.2 Container：容器

容器是镜像的运行实例。

```text
Container
  ├── Image Read-only Layers
  │
  ├── Container Writable Layer
  │
  ├── Runtime Configuration
  │
  ├── Network
  │
  └── Mounts
       ├── Volume
       ├── Bind Mount
       └── tmpfs
```

- 关键理解：
  - 镜像提供基础文件系统。
  - 容器拥有自己的可写层。
  - 容器可以挂载外部存储。
  - 容器删除时，可写层也会被删除。
  - Volume 和 Bind Mount 中的数据不随普通容器删除 而自动删除。

### 3.4. Network：网络

- Docker Network 解决：
  - 容器与容器通信。
  - 容器与宿主机通信。
  - 外部客户端访问容器服务。
  - 多个服务之间的网络隔离。

- 常见网络模式：

  | 网络模式 | 说明                     | 使用场景     |
  | -------- | ------------------------ | ------------ |
  | bridge   | 默认桥接网络             | 普通容器通信 |
  | host     | 共享宿主机网络命名空间   | 特殊网络需求 |
  | none     | 不配置常规网络连接       | 隔离场景     |
  | overlay  | 跨 Docker 主机的覆盖网络 | Swarm 等场景 |

  ❗特别注意：**默认 bridge 与自定义 bridge 不完全一样。**
  - 默认 bridge 网络通常通过 IP 通信。
  - 自定义 bridge 网络支持容器名称 DNS 解析。

  ```text
  自定义网络：app-network

  ┌──────────────┐
  │ FastAPI      │
  │ 172.x.x.2    │
  └──────┬───────┘
         │
         │ redis:6379
         ▼
  ┌──────────────┐
  │ Redis        │
  │ 172.x.x.3    │
  └──────────────┘
  ```

  容器之间可以使用 "服务名称" 或 "容器名称" 访问，不需要手动记 IP。  
  原理：Docker内置**嵌入式DNS服务器**，自动将“容器名称”解析为“动态IP”。

### 3.5. Volume：数据存储

Volume 用于实现容器数据持久化。

- Docker 的挂载类型主要有三种：命名卷、绑定挂载、tmpfs

  | 类型         | 数据位置              | 是否持久化到磁盘     | 管理方式    |
  | ------------ | --------------------- | -------------------- | ----------- |
  | Named Volume | Docker 管理的存储位置 | 是                   | Docker 管理 |
  | Bind Mount   | 宿主机指定路径        | 取决于宿主机文件系统 | 用户管理    |
  | tmpfs        | 宿主机内存            | 否                   | 内存管理    |

  - Named Volume：生产环境数据库、需要持久化的业务数据（Docker 全权管理，最安全）。
  - Bind Mount：开发环境代码热更新、配置文件注入（宿主机路径直接映射，所见即所得）。
  - tmpfs：敏感信息（密钥/Token）、高速临时缓存（纯内存，不落盘，重启即焚）

#### 3.5.1 Named Volume: Docker 创建和管理

创建：`docker volume create mysql-data`  
挂载：`docker run -d --name mysql  -v mysql-data:/var/lib/mysql mysql:8.0`

特点：

- 不依赖容器生命周期。
- 可以被多个容器挂载。
- 适合数据库数据持久化。
- 可以使用 Docker Volume Driver 扩展。

Linux 默认存储路径通常为：`/var/lib/docker/volumes/`;

但 macOS Docker Desktop 中，数据实际存储在 Linux 虚拟机内部，不应把这个 Linux 路径当成 macOS 宿主机直接可访问的目录。

#### 3.5.2 Bind Mount: 把宿主机指定目录挂载到容器

```bash
docker run -d \
  --name nginx \
  --mount type=bind,source=/Users/me/html,target=/usr/share/nginx/html \
  nginx
```

特点：

- 可以挂载文件或目录。
- 宿主机和容器共享同一份挂载内容。
- 适合开发阶段代码热更新。
- 路径由用户指定。

#### 3.5.3 tmpfs: 使用内存存储数据

```bash
docker run -d \
  --name app \
  --tmpfs /tmp \
  nginx
```

特点：

- 不持久化到磁盘。
- 容器停止或重启后，数据不保留。
- 适合临时数据和敏感临时文件。

---

## 第四部分：Dockerfile 与镜像构建

### 4.1. Dockerfile 是什么？

Dockerfile 是一个文本文件，通过一系列指令描述如何构建 Docker 镜像。

```text
Dockerfile
    │
    │ docker build
    ▼
  Image
    │
    │ docker run
    ▼
Container
```

Dockerfile 是构建镜像的说明书，不是容器配置文件。

### 4.2. Dockerfile 常见指令

| 指令        | 作用                     | 是否常用                |
| ----------- | ------------------------ | ----------------------- |
| FROM        | 指定基础镜像             | 必需                    |
| WORKDIR     | 设置工作目录             | 常用（整体替换）        |
| COPY        | 复制文件                 | 常用                    |
| ADD         | 复制文件，支持额外处理   | 慎用❗                  |
| RUN         | 构建阶段执行命令         | 常用                    |
| ENV         | 设置环境变量             | 常用（键值合并）        |
| ARG         | 定义构建参数             | 常用                    |
| EXPOSE      | 声明容器监听端口         | 常用（由 Compose 决定） |
| CMD         | 设置默认启动命令         | 常用（整体替换）        |
| ENTRYPOINT  | 设置容器入口程序         | 常用（整体替换）        |
| USER        | 指定运行用户             | 推荐（整体替换）        |
| VOLUME      | 声明挂载点               | 了解（键值合并）        |
| LABEL       | 设置镜像元数据           | 常用（键值合并）        |
| HEALTHCHECK | 定义容器健康检查         | 推荐（整体替换）        |
| STOPSIGNAL  | 设置停止容器的信号       | 了解（整体替换）        |
| SHELL       | 修改 Shell 指令解释方式  | 了解                    |
| ONBUILD     | 定义下游镜像构建触发指令 | 了解                    |

- 构建时指令（FROM/COPY/RUN/ARG）不可覆盖；
- 运行时指令（CMD/ENV/VOLUME/HEALTHCHECK 等）Compose 说了算。

  Compose 的哲学就是：镜像是"出厂默认"，Compose 是"现场调参"，现场永远大于出厂。

#### 4.2.1 FROM: 指定基础镜像

`FROM python:3.12-slim`

#### 4.2.2 WORKDIR: 指定工作目录

`WORKDIR /app` 后续相对路径指令默认以该目录为基准。 如果目录不存在，会自动创建。

#### 4.2.3 COPY: 将构建上下文中的文件复制到镜像

```dockerfile
COPY requirements.txt .
# COPY pyproject.toml uv.lock ./      【uv】

COPY src/ ./src/
```

❗ 注意：COPY 的源路径相对于构建上下文，不是 Dockerfile 所在目录。

- 构建上下文：docker build 时传给守护进程的整个目录树，由命令最后一个参数决定：

  ```bash
  docker build -f docker/Dockerfile .        # 上下文 = 当前目录
  docker build -f docker/Dockerfile ./app    # 上下文 = ./app
  ```

  - 源路径解析规则
    - 源路径相对**上下文根目录**，不是相对 Dockerfile 所在目录；
    - 不能使用 `../`跳出上下文（会被拒绝）；
    - 支持通配符，如 `COPY *.py /app/`。

#### 4.2.4 RUN: 在构建镜像期间执行命令

`RUN pip install --no-cache-dir -r requirements.txt`

RUN 在构建阶段执行，其产生的文件会进入镜像层。

#### 4.2.5 ENV 与 ARG

| 对比               | ARG                | ENV                    |
| ------------------ | ------------------ | ---------------------- |
| 作用               | 构建参数           | 环境变量               |
| 构建期间可用       | 是                 | 是                     |
| 运行容器时默认存在 | 否                 | 是                     |
| 可通过构建参数传入 | 是                 | 可以通过 -e 覆盖运行值 |
| 适用场景           | 构建版本、构建开关 | 应用运行配置           |

```dockerfile
ARG APP_VERSION=1.0

ENV APP_ENV=production

RUN echo "Building ${APP_VERSION}"
```

❗ 注意：ARG 和 ENV 都不是安全的密钥存储机制。不要把密码、Token 等敏感信息直接写进 Dockerfile 或构建参数。

#### 4.2.6 EXPOSE: 声明 容器应用 预计监听的端口

`EXPOSE 8000` EXPOSE 不会自动发布端口到宿主机。

真正发布端口需要：`docker run -p 8000:8000 my-api`

#### 4.2.7 CMD 与 ENTRYPOINT

1. ENTRYPOINT = 主程序（固定不变的"人"）
2. CMD = 默认参数（可以换的"活儿"）

最终执行的命令 = ENTRYPOINT + CMD 拼接起来。

| 对比               | CMD                | ENTRYPOINT         |
| ------------------ | ------------------ | ------------------ |
| 作用               | 默认启动命令或参数 | 容器入口程序       |
| 能否被运行参数替换 | 可以               | 通常不会被直接替换 |
| 常见用途           | 默认运行参数       | 固定启动程序       |

- demo

  ```dockerfile
  ENTRYPOINT ["python"]
  CMD ["app.py"]
  ```

  拼接结果就是 `python app.py`。
  1. 执行 docker run my-api，后面没加任何东西 → 用默认的 CMD，实际运行 python app.py。
  2. 执行 docker run my-api worker.py → run 后面带的 worker.py 会顶替掉 CMD 的 app.py，但 ENTRYPOINT 的 python 还在，所以实际运行 python worker.py。

- 为什么要分成两个，只用 CMD 不行吗？

  如果只写 `CMD ["python", "app.py"]`，那么 `docker run my-api worker.py`时，**整条命令**（连 python 带 app.py）都会被 `worker.py` 顶掉，容器会尝试直接执行 `worker.py` 这个文件——它不是可执行程序，多半直接报错。

  用 ENTRYPOINT 把"python"锁死，用户传参时只换脚本名，永远不会把解释器弄丢。所以笔记总结的用途就是：ENTRYPOINT 固定启动程序，CMD 提供默认参数。

- 关于"推荐使用 exec 形式"
  `["python", "app.py"]` 这种 JSON 数组写法就是 exec 形式，程序被直接启动；

  另一种 shell 写法（如 `CMD python app.py`）会先套一层 shell 再执行，信号传递等环节容易出问题，所以一般推荐数组写法。

  🔥 推荐使用 exec 形式

### 4.3. `.dockerignore`

`.dockerignore` 用于排除 "构建上下文中 不需要发送给构建器的"文件。

```dockerignore
.git
.venv
__pycache__
*.pyc
.pytest_cache
.mypy_cache
.ruff_cache
.env
dist
build
```

作用：

- 减少构建上下文。
- 加快构建速度。
- 减少无关文件进入镜像的风险。
- 避免把本地虚拟环境复制进容器。

❗注意：`.dockerignore` 并不能替代密钥管理。

### 4.4. 镜像分层机制

Docker 镜像由多个只读层组成。

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install -r requirements.txt

COPY src/ ./src/

CMD ["python", "-m", "src.main"]
```

逻辑上可以理解为：

```text
┌──────────────────────────┐
│ CMD / 启动配置            │
├──────────────────────────┤
│ COPY src/                │
├──────────────────────────┤
│ RUN pip install          │
├──────────────────────────┤
│ COPY requirements.txt    │
├──────────────────────────┤
│ WORKDIR /app             │
├──────────────────────────┤
│ Python 基础镜像           │
└──────────────────────────┘
```

❗ 注意：并不是每一条 Dockerfile 指令都会产生独立文件系统层。CMD、ENV、WORKDIR 等主要影响镜像配置或构建元数据；具体层的产生由构建指令和构建器实现决定。

- 为什么要分层？
  1. 复用已有镜像层。
  2. 减少重复下载。
  3. 利用构建缓存。
  4. 提高镜像构建效率。

  构建缓存优化: 推荐先复制依赖清单，再复制业务代码。

  ```dockerfile
    <!-- demo -->

  COPY requirements.txt .

  RUN pip install --no-cache-dir -r requirements.txt

  COPY src/ ./src/
  ```

  原因：如果只修改 src/ 中的代码，依赖安装层通常可以复用缓存。

### 4.5. 多阶段构建

多阶段构建允许一个 Dockerfile 使用多个 FROM 阶段。

```dockerfile
FROM python:3.12 AS builder

WORKDIR /app

COPY requirements.txt .

RUN pip install --prefix=/install -r requirements.txt


FROM python:3.12-slim AS runtime

WORKDIR /app

COPY --from=builder /install /usr/local

COPY src/ ./src/

CMD ["python", "-m", "src.main"]
```

作用：

- 分离构建环境和运行环境。
- 减少最终镜像中的无关依赖。
- 减少最终镜像体积。
- 降低生产环境攻击面。

注意：上面的示例仅适合依赖兼容的场景，复杂的 Python 原生扩展还需要处理系统库兼容问题。

### 4.6. Alpine 与 Slim

| 对比            | Alpine           | Slim          |
| --------------- | ---------------- | ------------- |
| 基础系统        | Alpine Linux     | 通常是 Debian |
| C 库            | musl             | glibc         |
| 镜像体积        | 通常更小         | 通常较小      |
| Python 依赖兼容 | 可能需要额外处理 | 通常更方便    |
| 原生扩展编译    | 可能较复杂       | 通常更容易    |

对于 Python 后端项目，建议优先考虑：`FROM python:3.12-slim`;

不要为了追求几 MB 的体积而增加依赖兼容成本。

### 4.7. 镜像构建、标签与发布

1. 构建：`docker build -t my-api:1.0 .`

   参数：
   - `-t`：指定镜像名称和标签。
   - `.`：指定构建上下文为当前目录。

2. 添加标签: `docker image tag my-api:1.0 username/my-api:1.0`
3. 登录仓库：`docker login`
4. 推送镜像:`docker push username/my-api:1.0`
5. 拉取镜像:`docker pull username/my-api:1.0`

完整流程：

```text
Dockerfile
    │
    ▼
docker build
    │
    ▼
Local Image
    │
    ▼
docker tag
    │
    ▼
docker push
    │
    ▼
Registry
    │
    ▼
docker pull
    │
    ▼
Production Container

```

## 第五部分：容器运行与生命周期

### 5.1 容器生命周期

```text
Created: 已创建，尚未运行
   │
   ▼
docker start: Running 正在运行
   │
   ├── docker stop:  Stopped 已停止
   │
   └── docker rm -f: Removed 已删除

```

容器退出不代表容器被删除。

### 5.2 docker run

基本语法： `docker run [OPTIONS] IMAGE [COMMAND] [ARG...]`

```bash
docker run -d \
  --name my-redis \
  -p 6379:6379 \
  --restart unless-stopped \
  redis:7
```

这里的 docker run 实际包含两个动作：创建容器、启动容器

### 5.3. 常见运行参数

- 基础运行

  | 参数          | 简写 | 作用               |
  | ------------- | ---- | ------------------ |
  | --detach      | -d   | 后台运行           |
  | --interactive | -i   | 保持标准输入打开   |
  | --tty         | -t   | 分配伪终端         |
  | --rm          | —    | 容器退出后自动删除 |
  | --name        | —    | 指定容器名称       |
  | --restart     | —    | 设置重启策略       |
  | --entrypoint  | —    | 覆盖入口程序       |
  | --workdir     | -w   | 指定工作目录       |

  补充：
  - -it 通常用于进入交互式容器。
  - -d 用于后台运行服务。
  - --rm 适合临时测试，不适合需要保留停止后容器的场景。
  - --restart=always 与 unless-stopped 有行为差异，后者尊重用户主动停止的状态。
    1. no： 不自动重启
    2. always： 始终尝试重启
    3. on-failure： 异常退出时重启
    4. unless-stopped： 除非人为停止，否则自动重启

- 网络配置

  | 参数          | 简写 | 作用                       |
  | ------------- | ---- | -------------------------- |
  | --publish     | -p   | 端口映射                   |
  | --publish-all | -P   | 自动发布 EXPOSE 声明的端口 |
  | --network     | —    | 指定网络                   |
  | --dns         | —    | 指定 DNS                   |
  | --add-host    | —    | 添加 hosts 映射            |
  | --hostname    | -h   | 指定容器主机名             |

  说明：
  1. 端口映射：`docker run -d -p 8080:80 nginx`, 宿主机: 8080、容器: 80
  2. 绑定地址：`-p 127.0.0.1:8080:80`仅在宿主机环回接口上发布。
     - `-p 8080:80`:通常发布到宿主机所有 IPv4 接口，具体还受 Docker 网络和防火墙配置影响。

- 存储配置

  | 参数           | 作用                      |
  | -------------- | ------------------------- |
  | -v             | 挂载 Volume 或 Bind Mount |
  | --mount        | 更明确的挂载语法          |
  | --tmpfs        | 挂载内存文件系统          |
  | --volumes-from | 从其他容器挂载卷          |

- 环境配置

  | 参数       | 作用             |
  | ---------- | ---------------- |
  | -e         | 设置环境变量     |
  | --env-file | 读取环境变量文件 |
  | -u         | 指定容器运行用户 |

- 资源限制

  | 参数          | 作用                   |
  | ------------- | ---------------------- |
  | --memory / -m | 限制内存               |
  | --cpus        | 限制 CPU 使用量        |
  | --cpu-shares  | 设置相对 CPU 权重      |
  | --memory-swap | 控制内存与交换空间使用 |

  ❗注意：CPU shares 是相对权重，不是固定 CPU 核心数量。

- 安全权限

  | 参数         | 作用                  |
  | ------------ | --------------------- |
  | --privileged | 特权模式              |
  | --cap-add    | 添加 Linux Capability |
  | --cap-drop   | 删除 Linux Capability |
  | --read-only  | 根文件系统只读        |

  生产环境尽量避免：`--privileged`, 优先采用最小权限原则。

### 5.4. 容器常用管理命令

| 命令           | 作用                         |
| -------------- | ---------------------------- |
| docker create  | 创建容器，不启动             |
| docker run     | 创建并启动                   |
| docker ps      | 查看运行中的容器             |
| docker ps -a   | 查看所有容器                 |
| docker start   | 启动已停止容器               |
| docker stop    | 正常停止容器                 |
| docker restart | 重启容器                     |
| docker kill    | 强制发送终止信号             |
| docker rm      | 删除容器                     |
| docker exec    | 在运行容器中执行命令         |
| docker attach  | 连接容器主进程的标准输入输出 |
| docker logs    | 查看容器日志                 |
| docker inspect | 查看详细配置                 |
| docker stats   | 查看资源使用                 |
| docker top     | 查看容器进程                 |
| docker cp      | 容器与宿主机复制文件         |

```bash
# 查看容器
docker ps -a

# 查看日志
docker logs -f my-api

# 进入容器
docker exec -it my-api /bin/sh

# 查看资源使用
docker stats

# 查看详细配置
docker inspect my-api

# 停止容器
docker stop my-api

# 删除容器
docker rm my-api
```

docker exec 与 docker attach 不一样：

- exec：在容器中创建并执行一个新进程。
- attach：连接到容器已有的主进程标准输入输出。

通常排查容器时优先使用 exec。

## 第六部分：Docker Compose

Docker Compose 不是用来构建单个镜像的，而是用来定义和管理一组相互协作的容器。

### 6.1. Docker Compose 是什么？

Docker Compose 是 Docker 官方提供的多容器应用定义和管理工具。

它通过 YAML 文件描述：

- 应用服务。
- 网络。
- 数据卷。
- 配置。
- 密钥。
- 服务依赖。
- 端口映射。
- 环境变量。

核心价值：将多个容器组织成一个完整的应用项目。

### 6.2. Compose 文件结构 -- compose.yaml

旧名称：docker-compose.yml

新名称：compose.yaml

```yaml
services:
  api: # 应用名字
    build: .
    container_name: my-api # 容器名称（一般不设，影响扩容）
    ports:
      - "8000:8000"
    depends_on:
      - db
    networks:
      - app-network

  db:
    image: postgres:17 # 镜像名称
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: change-me
      POSTGRES_DB: app_db
    volumes:
      - postgres-data:/var/lib/postgresql/data
    networks:
      - app-network

volumes:
  postgres-data:

networks:
  app-network:
    driver: bridge
```

### 6.3. Compose 顶级元素

| 顶级元素   | 作用                  | 重要程度 |
| ---------- | --------------------- | -------- |
| services   | 定义应用服务          | 核心     |
| volumes    | 定义数据卷            | 核心     |
| networks   | 定义网络              | 核心     |
| configs    | 定义配置资源          | 了解     |
| secrets    | 定义敏感配置资源      | 了解     |
| name       | 指定 Compose 项目名称 | 常用     |
| include    | 引入其他 Compose 配置 | 进阶     |
| extensions | 扩展字段              | 进阶     |

- Compose 会根据“项目名称”管理相关资源，例如：

  ```text
    myproject-api-1
    myproject-db-1
    myproject_default
    myproject_postgres-data
  ```

- 项目名称通过 `COMPOSE_PROJECT_NAME` 环境变量 或 命令行参数设置，优先级从高到低如下：
  1. 命令行 `-p` 参数：`docker compose -p myproject up`
  2. 环境变量 `COMPOSE_PROJECT_NAME`：可在 `.env` 文件或 Shell 中设置
  3. Compose 文件顶层 `name:` 字段：`name: myproject`（需 Compose V2）
  4. 默认值：Compose 文件所在目录的名称

### 6.4 services 常见配置

| 配置项         | 作用                                                |
| -------------- | --------------------------------------------------- |
| image          | 指定镜像                                            |
| build          | 从 Dockerfile 构建                                  |
| container_name | 指定容器名称                                        |
| ports          | 端口映射 [宿主机IP:]宿主机端口:容器端口[/协议]      |
| expose         | 仅声明 服务内部端口（默认不配置）                   |
| environment    | 设置环境变量                                        |
| env_file       | 读取环境变量文件                                    |
| volumes        | 挂载存储                                            |
| networks       | 指定网络                                            |
| depends_on     | 定义服务依赖                                        |
| restart        | 设置重启策略                                        |
| command        | 覆盖默认 CMD                                        |
| entrypoint     | 覆盖默认 ENTRYPOINT                                 |
| healthcheck    | 定义健康检查                                        |
| deploy         | 部署相关配置，具体支持取决于实现和运行模式          |
| resources      | 资源配置，具体位置和支持范围取决于 Compose 规范版本 |

### 6.5. depends_on

⚠️ 注意：depends_on 默认主要 保证服务启动顺序，不代表数据库已经可以正常接受连接。

如果希望等待数据库健康：

```yaml
services:
  api:
    build: .
    depends_on:
      db:
        condition: service_healthy

  db:
    image: postgres:17
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app"]
      interval: 10s
      timeout: 5s
      retries: 5
```

`db` 服务定义了 `healthcheck（pg_isready -U app）`。  
`api` 的 `depends_on` 指定 `condition: service_healthy`，意思是：**Compose 会等到 `db` 的健康检查连续通过、状态变为 `healthy` 后，才创建并启动 `api` 容器**。

- Compose 规定 condition 的三个值：
  1. service_started： 依赖容器已启动（默认行为）
  2. service_healthy： 依赖容器的 healthcheck 通过后才启动当前服务
  3. service_completed_successfully： 依赖容器成功退出（退出码 0）后才启动

这比简单依赖启动顺序更加可靠。但应用本身仍然应该具备数据库连接重试机制。

### 6.6. Compose 常用命令

| 命令                   | 作用                     |
| ---------------------- | ------------------------ |
| docker compose up -d   | 创建并启动服务           |
| docker compose down    | 停止并删除项目容器和网络 |
| docker compose stop    | 停止服务                 |
| docker compose start   | 启动已创建的服务         |
| docker compose restart | 重启服务                 |
| docker compose ps      | 查看服务状态             |
| docker compose logs    | 查看日志                 |
| docker compose exec    | 进入服务容器             |
| docker compose build   | 构建镜像                 |
| docker compose pull    | 拉取镜像                 |
| docker compose push    | 推送镜像                 |
| docker compose config  | 验证和展开配置           |
| docker compose rm      | 删除停止状态的容器       |
| docker compose top     | 查看服务进程             |

- 常用部署命令

  ```bash
  # 启动
  docker compose up -d

  # 指定文件
  docker compose -f compose.prod.yaml up -d

  # 查看状态
  docker compose ps

  # 查看日志
  docker compose logs -f api

  # 进入容器
  docker compose exec api sh

  # 停止服务
  docker compose stop

  # 下线
  docker compose down
  ```

- 特别注意：down 与 down -v:
  1. `docker compose down`
     - 默认删除：
       1. 容器。
       2. Compose 创建的网络。

     - 不会默认删除：
       1. Named Volumes。
       2. 外部网络。
       3. 外部卷。

  2. `docker compose down -v`
     还会删除 Compose 声明的非 external 命名卷和匿名卷。

  **数据库项目尤其要注意，不要随意使用 down -v。**

### 6.7. Compose 扩容

旧写法：`docker compose scale x2=3`

新写法：`docker compose up -d --scale api=3`

⚠️注意：如果服务配置了固定 container_name，通常不能正常扩展多个实例。

此外，扩容还需要考虑：

- 端口冲突。
- 数据共享。
- 服务发现。
- 负载均衡。
- 应用是否无状态。

Compose 扩容并不等于生产级集群编排。

## 第七部分：Docker 底层原理

### 7.1. Namespace：资源隔离

Namespace 是 Linux 内核提供的隔离机制。

| Namespace | 隔离内容        |
| --------- | --------------- |
| PID       | 进程 ID         |
| NET       | 网络            |
| MNT       | 挂载点          |
| UTS       | 主机名和域名    |
| IPC       | 进程间通信      |
| USER      | 用户和用户组 ID |
| CGROUP    | Cgroup 视图     |

作用：让容器中的进程看到相对独立的系统资源视图。

### 7.2. Cgroups：资源限制

Cgroups 用于控制和统计进程组的资源使用。

| 资源   | 作用         |
| ------ | ------------ |
| CPU    | CPU 使用控制 |
| Memory | 内存限制     |
| IO     | 磁盘读写控制 |
| PID    | 进程数量限制 |

- demo

  ```bash
  docker run -d \
    --name my-api \
    --memory=512m \
    --cpus=1 \
    nginx
  ```

  这意味着：
  - 内存限制 512 MB。
  - CPU 使用量限制为约一个 CPU 核心的计算能力。

### 7.3. Union Filesystem 与镜像分层

Docker 镜像使用分层文件系统机制。

- 常见存储驱动或实现包括：
  - OverlayFS。
  - overlay2（传统 Docker Engine 常见驱动名称）。
  - containerd snapshotters。

镜像层通常只读，容器在其上增加可写层

```text
Container
  │
  ├── Writable Layer
  │
  ├── Image Layer 3
  │
  ├── Image Layer 2
  │
  └── Image Layer 1
```

容器写入文件时，可能涉及 Copy-on-Write 机制。

⚠️ 注意：不同存储驱动的具体实现有所不同，不能把所有镜像分层行为都简单理解为完全相同的文件复制过程。

### 7.4. 容器的隔离边界

Docker 容器并不是绝对安全的隔离边界。

生产环境还需要关注：

- Linux Capability。
- Seccomp。
- AppArmor / SELinux。
- Rootless Docker。
- 用户权限。
- 只读根文件系统。
- 镜像漏洞扫描。
- 镜像来源可信度。

## 第八部分：生产环境实践

1. 镜像安全

   推荐：
   - 使用可信基础镜像。
   - 固定镜像版本。
   - 定期更新依赖。
   - 使用非 root 用户。
   - 扫描镜像漏洞。
   - 不将密码和 Token 写进镜像。
   - 使用最小化运行镜像。

2. 容器安全

   推荐：

   ```yaml
   services:
     api:
       image: my-api:1.0
       user: "1000:1000"
       read_only: true
       cap_drop:
         - ALL
       security_opt:
         - no-new-privileges:true
   ```

   实际使用时还需要根据应用的临时目录、文件写入和系统权限需求调整。

3. 数据备份

   特别是 PostgreSQL、MySQL、Redis 等服务。

   需要区分：`容器生命周期 ≠ 数据生命周期`

   建议：
   - 数据库使用 Named Volume。
   - 定期执行数据库逻辑备份。
   - 对重要数据进行异地备份。
   - 定期测试恢复流程。
   - 不要只依赖 Docker Volume。

   Volume 解决的是数据存储位置问题，不等于完整备份方案。

4. 日志管理

   常用：`docker logs -f my-api`

   生产环境建议：
   - 使用标准输出和标准错误输出。
   - 配置日志轮转。
   - 集中收集日志。
   - 设置保留期限。
   - 结合监控系统分析异常。

5. 健康检查

   Docker Healthcheck 可以检测容器内应用是否健康。

   但要注意：`容器 Running ≠ 应用 Healthy`

   容器进程仍然存在，不代表 API、数据库或其他服务正常。

## 总结

- Docker 的核心工作流程
  1. 编写 Dockerfile

     定义应用运行环境和镜像构建过程。

  2. 构建 Image

     通过 Docker Build 将 Dockerfile 转换为镜像。

  3. 发布 Image

     推送到 Docker Hub、Harbor 等 Registry。

  4. 创建 Container

     通过镜像创建应用运行实例。

  5. 配置 Network

     让不同容器可以相互通信。

  6. 配置 Volume

     让数据库等重要数据独立于容器生命周期。

  7. 使用 Compose 编排

     将 API、数据库、缓存等组织成完整应用。

  8. 部署与运维

     实现服务启动、监控、日志、备份和故障恢复。

- 最重要的四组关系：
  1. Dockerfile → Image → Container：解决应用如何构建和运行。
  2. Container → Network：解决容器如何通信。
  3. Container → Volume：解决容器如何保存数据。
  4. Compose → Services / Networks / Volumes：解决多个容器如何协同工作。

## 附录 A. Docker 常用命令体系

1. 镜像管理

   | 命令                 | 作用             |
   | -------------------- | ---------------- |
   | docker image ls      | 查看镜像         |
   | docker image pull    | 拉取镜像         |
   | docker image push    | 推送镜像         |
   | docker image build   | 构建镜像         |
   | docker image tag     | 添加镜像标签     |
   | docker image rm      | 删除镜像         |
   | docker image inspect | 查看镜像信息     |
   | docker image history | 查看镜像构建历史 |
   | docker image save    | 保存镜像到归档   |
   | docker image load    | 从归档加载镜像   |

2. 容器管理

   | 命令                     | 作用             |
   | ------------------------ | ---------------- |
   | docker container ls      | 查看运行中的容器 |
   | docker container ls -a   | 查看所有容器     |
   | docker container create  | 创建容器         |
   | docker container start   | 启动容器         |
   | docker container stop    | 停止容器         |
   | docker container restart | 重启容器         |
   | docker container kill    | 强制终止         |
   | docker container rm      | 删除容器         |
   | docker container exec    | 执行容器命令     |
   | docker container logs    | 查看日志         |
   | docker container inspect | 查看容器详情     |
   | docker container stats   | 查看资源使用     |
   | docker container cp      | 复制文件         |
   | docker container prune   | 清理停止的容器   |

3. 网络管理

   | 命令                      | 作用             |
   | ------------------------- | ---------------- |
   | docker network ls         | 查看网络         |
   | docker network create     | 创建网络         |
   | docker network inspect    | 查看网络详情     |
   | docker network connect    | 将容器连接到网络 |
   | docker network disconnect | 断开容器网络     |
   | docker network rm         | 删除网络         |
   | docker network prune      | 清理未使用网络   |

4. 卷管理

   | 命令                  | 作用         |
   | --------------------- | ------------ |
   | docker volume ls      | 查看卷       |
   | docker volume create  | 创建卷       |
   | docker volume inspect | 查看卷详情   |
   | docker volume rm      | 删除卷       |
   | docker volume prune   | 清理未使用卷 |

5. 构建管理

   | 命令                  | 作用             |
   | --------------------- | ---------------- |
   | docker build          | 构建镜像         |
   | docker buildx build   | 使用 Buildx 构建 |
   | docker builder prune  | 清理构建缓存     |
   | docker buildx ls      | 查看构建器       |
   | docker buildx inspect | 查看构建器详情   |

6. 系统管理

   | 命令                 | 作用                 |
   | -------------------- | -------------------- |
   | docker info          | 查看 Docker 环境信息 |
   | docker version       | 查看版本             |
   | docker system df     | 查看磁盘占用         |
   | docker system prune  | 清理未使用资源       |
   | docker system events | 查看 Docker 事件     |

7. Compose 管理

   | 命令                   | 作用               |
   | ---------------------- | ------------------ |
   | docker compose up      | 创建并启动服务     |
   | docker compose down    | 停止并删除项目容器 |
   | docker compose ps      | 查看服务状态       |
   | docker compose logs    | 查看日志           |
   | docker compose exec    | 执行容器命令       |
   | docker compose build   | 构建镜像           |
   | docker compose pull    | 拉取镜像           |
   | docker compose config  | 检查配置           |
   | docker compose restart | 重启服务           |

## 附录 B. 镜像下载失败与故障排查

1. 清理悬空镜像：`docker image prune`

   作用：删除未被容器引用的悬空镜像（通常是没有标签的镜像）。

   ⚠️ 注意：不能认为所有 <none> 镜像都一定是无用的，也不能认为该命令能解决所有下载失败问题。

2. 清理构建缓存: `docker builder prune`

   作用：清理未使用的构建缓存。

   如果需要清理更多缓存：`docker builder prune -a`
   ⚠️ 注意：这可能增加后续构建的时间。

3. 删除指定镜像:`docker image rm infiniflow/ragflow:dev`

   如果镜像被容器使用，可能需要先处理相关容器。

4. 清理未使用资源:`docker system prune`

   会清理未使用的容器、网络、悬空镜像和构建缓存等。

   ⚠️ 谨慎使用：`docker system prune -a --volumes`, 这会进一步清理未使用镜像和未使用卷，可能导致重要数据丢失。

5. 建议的排查顺序

   ```text
   镜像下载失败
         │
         ▼
   检查网络和 Registry 连通性
         │
         ▼
   检查镜像名称、Tag、权限
         │
         ▼
   检查磁盘空间
         │
         ▼
   查看 Docker 日志
         │
         ▼
   检查构建缓存或镜像缓存
         │
         ▼
   必要时重启 Docker Desktop
   ```

   **重启 Docker Desktop 不是必须操作**，应当作为排查手段之一，而不是每次失败都必须执行。

   常用排查命令：

   ```bash
   # 查看 Docker 状态
   docker info

   # 查看磁盘空间
   docker system df

   # 查看容器日志
   docker logs my-container

   # 查看详细信息
   docker inspect my-container

   # 查看构建缓存
   docker builder du
   ```

## 附录 C. 启动

### 本地启动

先手动启动 Docker Desktop 软件，然后通过命令行启动: `docker compose up -d [db(服务名)]`

### 远程启动

线上没有 Docker Desktop，只有 Docker Engine，它是系统服务，不需要手动"打开"：

1. 安装：通过包管理器安装 `docker-ce`;
2. 启动并设置开机自启：

   ```bash
       systemctl enable docker   # 设置开机自启（关键！）
       systemctl start docker    # 启动 Docker 引擎

      # == 1. 确认 Docker 引擎在运行 ==================
         sudo systemctl status docker   # 看到 active (running) 就 OK
         # 或
         docker info                    # 能返回信息就说明引擎正常
      # == 2. 然后才能执行 docker 命令 ==================
         docker ps
         docker compose up -d
         docker pull xxx
   ```

3. 管理：纯命令行操作，`systemctl "start/stop/restart" docker` 控制服务;

- 逻辑关系： Docker 引擎（dockerd 守护进程）是"地基"，所有 docker 命令都是客户端，需要连接到这个守护进程才能工作。地基没起来，命令自然全部报错——这和你本地遇到的报错是同一个原理

- 一个常见坑：权限问题
  线上默认只有 root 能执行 docker 命令，每次加 sudo 很麻烦。解决办法是把当前用户加入 docker 组：

  ```bash
  sudo usermod -aG docker $USER # 退出当前用户，重新登录，才能生效

  newgrp docker    # 让当前会话立即生效，无需重新登录
  ```

  之后就能直接敲 docker ps 而不用加 sudo 了
