# docker

![docker_架构示意图](./img/docker_架构示意图.png)

Docker 使用客户端-服务器架构；Docker 客户端和守护进程使用 REST API 通过 UNIX 套接字或网络接口进行通信。

## 概念

1. Dockerfile：一个文本文件，包含一系列指令，用于自动构建镜像。
2. 镜像（image）：一个只读模板，包含运行应用程序所需的所有内容：代码、运行时、库、环境变量和配置文件。
   - 例：雕版印刷的雕版

3. 容器（container）：镜像的运行实例。
   - 容器是轻量、可移植、隔离的运行环境。
   - 同一镜像可以启动多个容器，彼此隔离。
   - 例：用雕版印出的书页；

4. Volume(卷)：用于持久化容器数据；卷独立于容器生命周期，即使容器删除，数据仍保留。
   - 券：分为命名卷、绑定挂载（bind mount）、tmpfs 挂载（内存中）。
     1. 命名卷（Named Volume）：把数据保存到宿主机的磁盘上
        - 由 Docker 创建和管理；
        - 存储路径通常在 /var/lib/docker/volumes/ 下（Linux）；
        - 跨容器共享方便；
        - 支持 volume driver 扩展。
        - demo: `-v my-vol:/app/data`

     2. 绑定挂载（Bind Mount）：直接映射 宿主机的指定路径 到容器内；
        - 可挂载文件或目录；
        - 修改宿主机文件 = 修改容器内文件（双向同步）；
        - 路径必须绝对路径。
        - demo: `-v /host/path:/container/path`

5. 网络（Network）: 解决容器与外界、与容器之间通信；
   - Docker 提供多种网络驱动（bridge、host、overlay 等）。
   - 默认使用 bridge 网络，容器间可通过名称通信（需自定义网络）。

6. Docker Compose：用于定义和运行多容器 应用程序的工具。
   - 使用 docker-compose.yml 文件配置服务(容器)、网络、卷等；
   - 通过 docker-compose up 一条命令，就可以启动整个应用栈；（前端、后端、数据库、缓存 redis、负载均衡等多个服务器）

7. Docker Daemon(守护进程) 与 Client(客户端):
   - Docker Client(Docker 客户端)：用户使用的命令行工具，客户端通过 REST API 与守护进程通信，并指示它该做什么。
   - Docker Daemon（Docker 守护进程）：一个长期运行在后台的进程（dockerd）；
     1. 侦听 Docker API 请求并管理 Docker 对象（例：镜像、容器、网络和卷）。
     2. 还可以与其他守护进程通信来管理 Docker 服务。

8. Docker Desktop: 面向开发者的一体化桌面应用程序，用于在 Windows 和 macOS 上轻松使用 Docker。

   包含组件：
   - Docker Client（docker CLI）
   - Docker Daemon（运行在后台 VM 中，如 WSL2 或 Hyper-V）
   - Docker Compose
   - Kubernetes（可选）
   - GUI 界面（查看容器、镜像、资源使用等）

9. Docker Hub / Registry（镜像仓库）：用于存储和分发镜像的服务。
   - Docker Hub 是官方公共仓库（https://hub.docker.com）
   - 也可以搭建私有 Registry。

10. Namespace 与 Cgroups（底层技术）
    - Namespaces：实现进程、网络、用户、挂载点等的隔离。
    - Cgroups（Control Groups）：限制、记录和隔离资源使用（CPU、内存等）。

## 开发流程

1. 构建镜像：使用 Dockerfile 创建镜像。
2. 推送镜像到注册表：将镜像上传到 Docker Hub 或私有注册表中。
3. 拉取镜像：通过 docker pull 从注册表中拉取镜像。
4. 运行容器：使用镜像创建并启动容器。
5. 管理容器：使用 Docker 客户端命令管理正在运行的容器（例如查看日志、停止容器、查看资源使用情况等）。
6. 网络与存储：容器之间通过 Docker 网络连接，数据通过 Docker 卷或绑定挂载进行持久化。

## Dockerfile：制作镜像 / 镜像分层机制

1. 常见指令：
   - FROM: 基础环境；例: node:14-alpine`【必须】`
   - LABEL: 为镜像添加键值对形式的标签（如作者、版本、描述）。
   - RUN: 在镜像构建过程中执行 shell 命令（每条 RUN 创建一个新层，例：yarn install --production）。
   - COPY: 将宿主机的文件或目录复制到镜像中。
   - ADD: 高级复制（慎用）
   - WORKDIR: 设置工作目录,如果不存在会自动创建。(后续 RUN、CMD、COPY 等指令的默认目录，例：/usr/local/app)
   - ENV: 设置环境变量。
   - EXPOSE: 声明容器运行时监听的端口。
   - CMD / ENTRYPOINT: 指定容器启动时运行的默认命令`【必需其一】`（例如：CMD ["python", "app.py"]）。
   - .dockerignore（配套文件）
   - VOLUME: 数据持久化提示(仅提示)
   - USER: 指定用户（安全推荐， 非 root 运行）
   - HEALTHCHECK:健康探测（生产推荐）

   alpine:基于 linux 的 alpine 发行版构建的，小几十 M

   ```Dockerfile demo
     FROM python:3.9
     COPY . /app
     WORKDIR /app
     RUN pip install -r requirements.txt
     CMD ["python", "app.py"]
   ```

2. 构建镜像: -t === -tag(标签)
   - 在构建期间给镜像打标签： `docker build -t my-username/my-image .` 最后的点（.）指当前文件夹;
   - 如果已经构建了镜像，则可以使用以下 `docker image tag`命令向图像添加另一个标签：
     `docker image tag my-username/my-image another-username/another-image:v1`

3. 发布镜像：`docker push my-username/my-image`
4. 多阶段构建：CI/CD、流水线
   - 对于 JavaScript、Ruby 或 Python 等解释性语言，您可以在一个阶段中构建和缩小代码，并将生产就绪文件复制到较小的运行时映像。这会优化您的部署映像。
   - 对于 C、Go 或 Rust 等编译语言，多阶段构建可让您在一个阶段进行编译，并将编译后的二进制文件复制到最终的运行时映像中。无需将整个编译器捆绑到最终映像中。

![容器与镜像存储机制-1](./img/docker-容器与镜像存储机制-1.png)
![容器与镜像存储机制-2](./img/docker-容器与镜像存储机制-2.png)
![docker-应用](./img/docker-应用.png)

## 下载镜像失败，处理

1. 清理“悬空”镜像（安全，推荐）: `docker image prune`

   这个命令只删除那些下载失败、标签为 <none> 的残留文件，绝对不会删除任何有名字（如 nginx, postgres）的正常镜像。

2. 清理构建缓存（针对 EOF 错误有效）:`docker builder prune`

   如果你是在构建过程中或者拉取层级时报错，清理 BuildKit 缓存通常能解决卡顿，且不影响已有镜像。

3. 精确删除报错的那一个镜像（手术刀式清理）:
   - 第一步：找到镜像名 ( docker-compose.yml 中的 image 字段,例: infiniflow/ragflow:dev)
   - 第二步：精准删除`docker rmi infiniflow/ragflow:dev`

4. 重启 Docker Desktop（必须做）

## 启动容器 -- 命令行 （了解，不做重点）

docker run [OPTIONS] IMAGE [COMMAND] [ARG...]

docker run -dp 127.0.0.1:3000:3000 getting-started

docker run -dp 0.0.0.0:3000:3000 YOUR-USER-NAME/getting-started

docker run -d --name my-redis -p 6379:6379 --restart=always redis:latest

绑定 127.0.0.1 仅将容器的端口公开给环回接口。但是，绑定到 0.0.0.0 会在主机的所有接口上公开容器的端口，使其可供外界使用。

- 💡 实用技巧
  1. 短参数可以合并：docker run -i -t -d 可以简写为 docker run -itd
  2. 查看完整参数列表：直接运行 docker run --help 可以看到所有可用选项

- 常用
  1. -d: 后台运行
  2. -p: 端口映射
  3. -it: 交互式运行
  4. -v: 挂载卷
  5. -e: 设置环境变量
  6. --name: 容器名称
  7. --restart: 容器启动失败时重启
  8. --network: 容器网络
  9. --rm: 容器退出时自动删除容器
  10. --detach: 后台运行
  11. --publish: 端口映射
  12. --mount: 挂载卷
  13. --volume: 挂载卷
  14. --env: 设置环境变量
  15. --entrypoint: 容器启动时执行的命令
  16. --detach-keys: 容器退出时自动删除容器
  17. --interactive: 交互式运行
  18. --tty: 交互式运行
  19. --env-file: 读取环境变量

- 🚀 基础运行控制

  | 参数            | 简写 | 说明                                                        | 示例                         |
  | --------------- | ---- | ----------------------------------------------------------- | ---------------------------- |
  | `--detach`      | `-d` | 后台运行容器                                                | `docker run -d nginx`        |
  | `--interactive` | `-i` | 保持标准输入打开                                            | `docker run -i ubuntu`       |
  | `--tty`         | `-t` | 分配伪终端                                                  | `docker run -it ubuntu bash` |
  | `--rm`          | -    | 容器退出后自动删除（适合临时测试）                          | `docker run --rm alpine`     |
  | `--name`        | -    | 指定容器名称（默认随机生成）                                | `--name my_redis`            |
  | `--restart`     | -    | 重启策略：`no` / `on-failure` / `always` / `unless-stopped` | `--restart=always`           |
  | `--entrypoint`  | -    | 覆盖镜像默认的入口命令                                      | `--entrypoint /bin/sh`       |

- 🌐 网络配置

  | 参数            | 简写 | 说明                                    | 示例                          |
  | --------------- | ---- | --------------------------------------- | ----------------------------- |
  | `--publish`     | `-p` | 端口映射（宿主机端口:容器端口）         | `-p 6379:6379`                |
  | `--publish-all` | `-P` | 自动映射所有暴露端口到随机宿主机端口    | `docker run -P nginx`         |
  | `--network`     | -    | 指定网络模式（bridge/host/none/自定义） | `--network=host`              |
  | `--dns`         | -    | 自定义 DNS 服务器                       | `--dns=8.8.8.8`               |
  | `--add-host`    | -    | 添加主机名到 IP 的映射                  | `--add-host="db:192.168.1.1"` |
  | `--hostname`    | `-h` | 指定容器主机名                          | `-h my-host`                  |

- 💾 存储与数据管理

  | 参数             | 简写 | 说明                                       | 示例                                         |
  | ---------------- | ---- | ------------------------------------------ | -------------------------------------------- |
  | `--volume`       | `-v` | 挂载宿主机目录或命名卷                     | `-v /data:/app/data`                         |
  | `--mount`        | -    | 更灵活的挂载方式（支持 bind/volume/tmpfs） | `--mount type=bind,source=/data,target=/app` |
  | `--tmpfs`        | -    | 挂载内存文件系统                           | `--tmpfs /tmp:size=100m`                     |
  | `--volumes-from` | -    | 从其他容器挂载卷                           | `--volumes-from db_container`                |

- ⚙️ 环境与配置

  | 参数         | 简写 | 说明                         | 示例                    |
  | ------------ | ---- | ---------------------------- | ----------------------- |
  | `--env`      | `-e` | 设置环境变量                 | `-e REDIS_PASSWORD=123` |
  | `--env-file` | -    | 从文件批量读取环境变量       | `--env-file=.env`       |
  | `--workdir`  | `-w` | 指定容器内工作目录           | `-w /app`               |
  | `--user`     | `-u` | 指定运行用户（UID 或用户名） | `--user=1000`           |

- 📊 资源限制

  | 参数              | 说明                     | 示例               |
  | ----------------- | ------------------------ | ------------------ |
  | `--memory` / `-m` | 内存上限（支持 b/k/m/g） | `-m 512m`          |
  | `--cpus`          | 限制 CPU 核心数          | `--cpus=1.5`       |
  | `--cpu-shares`    | CPU 权重（默认 1024）    | `--cpu-shares=512` |
  | `--memory-swap`   | 内存 + swap 总量限制     | `--memory-swap=1g` |

- 🔒 安全与权限

  | 参数           | 说明                            | 示例                  |
  | -------------- | ------------------------------- | --------------------- |
  | `--privileged` | 特权模式，拥有所有 capabilities | `--privileged`        |
  | `--cap-add`    | 添加特定权限                    | `--cap-add=NET_ADMIN` |
  | `--cap-drop`   | 移除特定权限                    | `--cap-drop=ALL`      |
  | `--read-only`  | 容器根文件系统只读              | `--read-only`         |

## 查看容器：docker ps

1. 确认容器是否在运行 docker ps | grep my-redis
2. 查看容器日志，看 Redis 是否正常启动 docker logs my-redis

## 进入容器：docker exec

docker exec -it my-redis redis-cli ping

## docker Compose：docker 批量管理容器的工具

compose.yaml ：代替命令行

- 上线：docker compose up -d （创建容器并启动）

  docker compose -f docker-compose.yml up -d（-f:-file； 指定 yaml 文件）

- 下线：docker compose down （移除容器及相关的资源）
- 启动：docker compose start x1 x2 x3 （x1 x2：yaml 中配置的应用名字）
- 停止：docker compose stop x1 x2
- 扩容：docker compose scale x2=3（应用的实例启动 3 份）

* 顶级元素：
  1. services：服务
  2. networks：网络
  3. volumes：卷
  4. configs：配置
  5. secrets：密钥
  6. name：同一个项目下的不同镜像，打组的组名（不写：默认 docker）
     - 例如：RAGflow 项目有: ragflow-cpu、minio、redis、es01、mysql 镜像组成

  [docker-compose.yaml](./img/docker-compose.yaml)

## ========== docker 指令 ===========

### 一、基本命令

| 命令           | 描述                       | 示例                                   |
| :------------- | :------------------------- | :------------------------------------- |
| docker run     | 创建并启动一个容器         | docker run -it ubuntu bash             |
| docker ps      | 列出当前运行的容器         | docker ps                              |
| docker ps -a   | 列出所有容器，包括未运行的 | docker ps -a                           |
| docker stop    | 停止一个运行中的容器       | docker stop [CONTAINER_ID]             |
| docker start   | 启动一个已停止的容器       | docker start [CONTAINER_ID]            |
| docker restart | 重启容器                   | docker restart [CONTAINER_ID]          |
| docker rm      | 删除一个或多个容器         | docker rm [CONTAINER_ID]               |
| docker pull    | 从仓库拉取一个镜像         | docker pull ubuntu                     |
| docker images  | 列出本地存储的镜像         | docker images                          |
| docker rmi     | 删除一个或多个镜像         | docker rmi [IMAGE_ID]                  |
| docker build   | Dockerfile 构建镜像        | docker build -t my-image:tag .         |
| docker exec    | 在运行的容器中执行命令     | docker exec -it [CONTAINER_ID] bash    |
| docker logs    | 获取容器的日志             | docker logs [CONTAINER_ID]             |
| docker commit  | 从修改过的容器创建新的镜像 | docker commit [CONTAINER_ID] new-image |
| docker inspect | 获取容器或镜像的详细信息   | docker inspect [CONTAINER ID/IMAGE_ID] |

### 二、镜像管理指令

| 命令           | 描述                         | 示例                                        |
| -------------- | ---------------------------- | ------------------------------------------- |
| docker images  | 列出本地的所有镜像           | docker images                               |
| docker pull    | 从镜像仓库拉取指定的镜像     | docker pull ubuntu:18.04                    |
| docker push    | 将本地镜像推送到镜像仓库     | docker push myrepo/myimage:tag              |
| docker rmi     | 删除一个或多个本地存储的镜像 | docker mi ubuntu                            |
| docker build   | 使用 Dockerfile 构建新的镜像 | docker build -t myimage.                    |
| docker history | 显示镜像的历史信息           | docker history myimage                      |
| docker inspect | 显示镜像的详细信息           | docker inspect ubuntu                       |
| docker tag     | 为镜像添加一个新的标签       | docker tag ubuntu:18.04 myubuntu:latest     |
| docker save    | 将镜像保存为 tar 归档文件    | docker save myimage > myimage.tar           |
| docker load    | 从 tar 归档文件加载镜像      | docker load < myimage.tar                   |
| docker import  | 从归档文件创建镜像           | docker import mycontainer.tar myimage       |
| docker export  | 将容器快照导出为归档文件     | docker export mycontainer > mycontainer.tar |
| docker create  | 创建一个新容器但不启动它     | docker create ubuntu: 18.04                 |
| docker commit  | 从容器创建镜像               | docker commit mycontainer mynewimage        |

### 三、容器管理指令

| 命令           | 描述                                  | 示例                                       |
| -------------- | ------------------------------------- | ------------------------------------------ |
| docker run     | 创建一个新容器并运行一个命令          | docker run -it ubuntu /bin/bash            |
| docker ps      | 列出当前运行中的容器                  | docker ps                                  |
| docker ps -a   | 列出所有容器，包括未运行的            | docker ps -a                               |
| docker stop    | 停止一个或多个运行中的容器            | docker stop [CONTAINER_ID]                 |
| docker start   | 启动一个或多个已停止的容器            | docker start [CONTAINER_ID]                |
| docker restart | 重启一个或多个容器                    | docker restart [CONTAINER_ID]              |
| docker kill    | 立即终止容器的运行                    | docker kill [CONTAINER_ID]                 |
| docker rm      | 删除一个或多个容器                    | docker rm [CONTAINER_ID]                   |
| docker exec    | 在运行的容器中执行命令                | docker exec -it [CONTAINER_ID] /bin/bash   |
| docker attach  | 连接到正在运行的容器                  | docker attach [CONTAINER_ID]               |
| docker cp      | 从容器中复制文件/目录到主机，反之亦然 | docker [CONTAINER_ID]:/path/to/file / dest |

### 四、数据管理与卷指令

| 命令                  | 描述                                       | 示例                                                                                                            |
| --------------------- | ------------------------------------------ | --------------------------------------------------------------------------------------------------------------- |
| docker volume create  | 创建一个新的卷                             | docker volume create my_volume                                                                                  |
| docker volume Is      | 列出所有卷                                 | docker volume Is                                                                                                |
| docker volume inspect | 显示指定卷的详细信息                       | docker volume inspect my_volume                                                                                 |
| docker volume rm      | 删除一个或多个卷                           | docker volume rm my_volume                                                                                      |
| docker volume prune   | 删除所有未使用的卷                         | docker volume prune                                                                                             |
| docker cp             | 从主机复制文件到容器，或者从容器复制到主机 | docker cp foo.txt mycontainer:/foo.txt                                                                          |
| docker create         | 创建一个新容器，用于数据卷                 | docker create -v /dbdata --name dbstore training/postgres                                                       |
| docker run -v         | 在运行容器时挂载卷                         | docker run -d -P --name web -v /webapp training/webapp python app.py                                            |
| docker run --mount    | 使用更详细的挂载配置运行容                 | docker run --mount source=my_volume,target=/data my_image                                                       |
| docker service create | 在服务中使用卷                             | docker service create --replicas=1 --name my_service --mount type=volume,source=my_volume,target=/data my_image |

## 本地安装

windows 需要 wsl 安装 ubuntu, docker 才能正常工作（Hyper-V 与其他虚拟机冲突 -- 不用，例如 Android Studio 中的虚拟机）；
