# docker-compose-demo

```yaml
services:
  # ==========================
  # 1. MySQL 数据库服务
  # ==========================
  mysql: # 应用名字
    image: mysql:8.0 # image: 镜像名称:标签

    # 容器环境变量
    environment:
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
      MYSQL_DATABASE: wordpress
      MYSQL_USER: wordpress
      MYSQL_PASSWORD: ${MYSQL_PASSWORD}

    # 数据持久化
    volumes:
      - mysql-data:/var/lib/mysql

      # 自定义 MySQL 配置文件
      - /app/myconf:/etc/mysql/conf.d:ro

    # 网络
    networks:
      - blog

    # 健康检查
    healthcheck:
      test:
        - CMD
        - mysqladmin
        - ping
        - -h
        - 127.0.0.1
        - -uroot
        - -p$${MYSQL_ROOT_PASSWORD} # $$ 是 Compose 的转义语法，作用是"输出一个字面量 $"，而不是读取变量
      interval: 10s
      timeout: 5s
      retries: 10
      start_period: 30s

    # 重启策略
    restart: unless-stopped

  # ==========================
  # 2. WordPress 应用服务
  # ==========================
  wordpress: # 应用名字
    image: wordpress

    # 端口映射
    ports:
      - "127.0.0.1:8080:80" # 宿主机IP:宿主机端口:容器端口

    # 数据库连接配置
    environment:
      WORDPRESS_DB_HOST: mysql:3306
      WORDPRESS_DB_USER: wordpress
      WORDPRESS_DB_PASSWORD: ${MYSQL_PASSWORD}
      WORDPRESS_DB_NAME: wordpress

    # WordPress 数据持久化
    volumes:
      - wordpress-data:/var/www/html

    # 网络
    networks:
      - blog

    # 等待 MySQL 健康检查通过
    depends_on:
      mysql:
        condition: service_healthy

    # 重启策略
    restart: unless-stopped

# ==========================
# 3. 数据卷声明
# ==========================
volumes:
  mysql-data:
  wordpress-data:

# ==========================
# 4. 网络声明
# ==========================
networks:
  blog:
    driver: bridge
```

```dotenv
MYSQL_ROOT_PASSWORD=your_strong_root_password
MYSQL_PASSWORD=your_strong_app_password
```

- compose.yaml怎么读取环境变量
  1. Compose 启动时自动扫描同目录下的 `.env`，将其中定义的键值对作为**模板变量**，替换 `compose.yaml` 中所有 `${VAR}` 占位符

  2. 如果 `.env` 不在同目录，可以通过命令行参数指定：`docker compose --env-file ./config/prod.env up -d`;
     但注意：`--env-file`指定的文件**仅用于替换 Compose 文件中的 `${VAR}`**，不会自动注入到容器内部

- 两种写法在 YAML 中代表不同的数据结构：

  | 写法         | 数据结构              | 含义             |
  | :----------- | :-------------------- | :--------------- |
  | `key: value` | **映射（Map/字典）**  | 一个键对应一个值 |
  | `- value`    | **序列（List/数组）** | 一组有序的元素   |

  为什么有的用列表，有的用键值对？ 取决于 Compose 规范中该字段的定义：

  | 字段          | 类型   | 原因                           |
  | :------------ | :----- | :----------------------------- |
  | `image`       | 字符串 | 一个容器只能用一个镜像         |
  | `restart`     | 字符串 | 重启策略只能选一种             |
  | `volumes`     | 列表   | 可以挂载多个卷                 |
  | `ports`       | 列表   | 可以映射多个端口               |
  | `networks`    | 列表   | 可以加入多个网络               |
  | `environment` | 映射   | 多个环境变量，每个有唯一的 key |

## 服务之间的完整工作原理

1. 启动过程

   ```text
   docker compose up -d
             │
             ▼
       读取 compose.yaml
             │
             ▼
       解析环境变量 .env
             │
             ▼
       检查镜像是否存在
             │
             ▼
       创建 Docker 网络 blog
             │
             ▼
         创建数据卷
             │
             ▼
       创建 MySQL 容器
             │
             ▼
       MySQL 初始化数据库
             │
             ▼
       MySQL 健康检查通过
             │
             ▼
       创建 WordPress 容器
             │
             ▼
       WordPress 连接 MySQL
             │
             ▼
       应用正常运行
   ```

   实际过程中，Docker Compose 会根据依赖关系协调服务的创建和启动。

2. 两种通信方式

   | 通信方向           | 地址           | 是否需要 ports |
   | ------------------ | -------------- | -------------- |
   | 浏览器 → WordPress | 127.0.0.1:8080 | 需要           |
   | WordPress → MySQL  | mysql:3306     | 不需要         |

   🔥 记住一个原则：容器之间通过 Docker 网络通信，宿主机通过端口映射访问容器。

3. 服务名称、容器名称、镜像名称的区别

   ```yaml
   services:
     mysql:
       container_name: my-mysql # ❗不建议指定，通常Compose 会自动生成容器名称（有利于扩容）
       image: mysql:8.0
   ```

   | 名称     | 值        | 作用                          |
   | -------- | --------- | ----------------------------- |
   | 服务名称 | mysql     | Compose 管理和容器间 DNS 通信 |
   | 容器名称 | my-mysql  | Docker 容器的固定名称         |
   | 镜像名称 | mysql:8.0 | 创建容器所使用的镜像          |

   自动生成的，这样可以避免不同项目之间容器名称冲突。

   ```text
   项目名-mysql-1
   项目名-wordpress-1
   ```

   - 项目名称通过 `COMPOSE_PROJECT_NAME` 环境变量 或 命令行参数设置，优先级从高到低如下：
     1. 命令行 `-p` 参数：`docker compose -p myproject up `
     2. 环境变量 `COMPOSE_PROJECT_NAME`：可在 `.env` 文件或 Shell 中设置
     3. Compose 文件顶层 `name:` 字段：`name: myproject`（需 Compose V2）
     4. 默认值：Compose 文件所在目录的名称

- 只需要把每个项目拆解成：
  1. 需要哪些服务？ → services
  2. 每个服务使用什么镜像？ → image
  3. 每个服务需要什么配置？ → environment
  4. 服务之间如何通信？ → networks
  5. 哪些数据需要保存？ → volumes
  6. 哪些服务依赖其他服务？ → depends_on
  7. 如何判断服务可用？ → healthcheck
  8. 如何控制服务运行？ → restart

## 配置检查 🔥

`docker compose config`: 会解析 Compose 文件，并输出合并、规范化后的配置。

可以检查：

- YAML 语法是否正确。
- 环境变量是否成功解析。
- 服务配置是否有效。
- 网络和卷引用是否正确。

启动前先执行：

```bash
docker compose config
docker compose up -d
docker compose ps
```
