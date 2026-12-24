# Alembic + SQLAlchemy + PostgreSQL + FastAPI 完整集成

这四个组件构成一套非常典型的 Python 后端数据库开发体系。

建议不要把它们理解成四个独立工具，而是理解成一条完整的数据访问链:

**FastAPI 负责接收请求，SQLAlchemy 负责数据库访问，PostgreSQL 负责数据存储，Alembic 负责数据库结构版本管理。**

下面以一个实际项目为例，使用:

- Python 3.11+
- uv: 项目与依赖管理
- FastAPI: Web API 框架
- SQLAlchemy 2.0: ORM 和数据库访问
- PostgreSQL: 关系型数据库
- Alembic: 数据库迁移
- asyncpg: PostgreSQL 异步驱动
- Pydantic: 请求与响应数据校验

采用全异步架构，适合作为后续 AI 应用后端的基础。

> 本文重点: 理解组件职责与调用关系，搭建异步数据库项目，完成模型定义、自动迁移、事务管理、API
> CRUD，并明确开发、测试和生产部署中的边界。

---

## 一、四个组件的关系

```text
FastAPI: HTTP 请求、路由、依赖注入、响应
   │ Session / CRUD
   ▼
SQLAlchemy 2.0: ORM、SQL 构建、Engine、Session、Transaction
   │ asyncpg 驱动 / SQL
   ▼
PostgreSQL: 数据存储、SQL 执行、事务、索引、约束

Alembic: 独立于 API 请求的数据结构迁移管理
```

Alembic 通过「“SQLAlchemy 的 MetaData” 和 “数据库连接”」 管理数据库结构，不处于普通 HTTP 请求的数据查询链路中。

### 1.1 各组件职责

| 组件       | 核心职责                 | 不负责什么         |
| ---------- | ------------------------ | ------------------ |
| FastAPI    | API、依赖注入、请求响应  | 不管理数据库结构   |
| SQLAlchemy | ORM、SQL、连接池、事务   | 不负责迁移历史     |
| PostgreSQL | 数据存储、事务、SQL 执行 | 不管理 Python 模型 |
| Alembic    | 版本迁移、升级、降级     | 不负责业务 CRUD    |

### 1.2 运行时调用关系

```text
HTTP Request
    |
    v
FastAPI Router
    |
    +---- Depends(get_db)
    |         |
    |         v
    |     AsyncSession
    |         |
    v         v
Service / Use Case
    |
    v
Repository
    |
    v
SQLAlchemy ORM / Core
    |
    v
AsyncEngine -> asyncpg -> PostgreSQL
```

### 1.3 数据库结构迁移是另一条独立链路

```text
SQLAlchemy Models
      |
      v
Base.metadata
      |
      | Alembic autogenerate（比较模型与数据库）
      v
Migration Script（人工审查）
      |
      | alembic upgrade head
      v
PostgreSQL Schema
      |
      v
alembic_version
```

**关键区别: **

1. SQLAlchemy Model 是 Python 层的数据库结构描述；
   - 描述"代码期望的结构"；
   - 不等于 PostgreSQL 中真实存在的表。

2. PostgreSQL 保存"当前真实结构和数据"。
3. Alembic Migration 是 数据库结构变更记录；
   - 描述"从一个结构版本变更到另一个结构版本"。
   - 不等于 SQLAlchemy Model。

4. `alembic_version` 记录数据库已经应用到哪个 revision。

❗修改模型文件，不会自动修改数据库；必须生成并审查迁移脚本，再执行迁移。

---

## 二、整体项目架构

推荐采用 `src` 布局，并将数据库基础设施、模型、Repository、Service、API
分层:

```bash
fastapi-project/
├── pyproject.toml
├── uv.lock
├── .env
├── .env.example
├── .gitignore
├── compose.yaml
├── alembic.ini
├── alembic/ # 数据库版本迁移
│   ├── env.py
│   ├── script.py.mako
│   └── versions/
│       └── xxxx_create_users.py
│
└── src/
    └── app/
        ├── __init__.py
        ├── main.py
        │
        ├── core/
        │   ├── __init__.py
        │   └── config.py
        │
        ├── database/ # Engine、Session、Base
        │   ├── __init__.py
        │   ├── base.py
        │   ├── session.py
        │   └── dependencies.py
        │
        ├── models/ # ORM 数据模型
        │   ├── __init__.py
        │   └── user.py
        │
        ├── schemas/ # 校验输入、定义输出
        │   ├── __init__.py
        │   └── user.py
        │
        ├── repositories/ # 数据库查询与持久化
        │   ├── __init__.py
        │   └── user.py
        │
        ├── services/ # 业务逻辑
        │   ├── __init__.py
        │   └── user.py
        │
        └── api/
            ├── __init__.py
            └── routes/
                ├── __init__.py
                └── users.py
```

---

## 三、第一步: 创建项目与安装依赖

### 3.1 初始化

```bash
mkdir fastapi-project
cd fastapi-project

uv init --bare # 极简初始化
uv python pin 3.12

# 安装依赖:
uv add fastapi "uvicorn[standard]"
uv add sqlalchemy alembic asyncpg
uv add pydantic-settings

# 开发依赖:
uv add --dev pytest pytest-asyncio httpx

# 查看依赖:
uv tree
```

| 依赖              | 作用                |
| ----------------- | ------------------- |
| fastapi           | Web 框架            |
| uvicorn           | ASGI 服务器         |
| sqlalchemy        | ORM 和数据库访问    |
| alembic           | 数据库迁移          |
| asyncpg           | PostgreSQL 异步驱动 |
| pydantic-settings | 环境配置管理        |
| pytest            | 测试                |
| httpx             | API 测试客户端      |

### 3.2 配置 `pyproject.toml`

`src` 布局建议配置构建系统和包发现，使项目可以通过可编辑安装正常导入:

```toml
[project]
name = "fastapi-project"
version = "0.1.0"
description = "FastAPI + SQLAlchemy + Alembic"
requires-python = ">=3.11"
dependencies = [
    "fastapi",
    "uvicorn[standard]",
    "sqlalchemy",
    "alembic",
    "asyncpg",
    "pydantic-settings",
]

[dependency-groups]
dev = [
    "pytest",
    "pytest-asyncio",
    "httpx",
]

[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

[tool.hatch.build.targets.wheel]
packages = ["src/app"]
```

- 安装当前项目:

```bash
uv sync
```

- `[build-system]`: 用于定义项目如何被构建/安装。它不代表生产部署必须发布到PyPI。普通应用也可以采用可编辑安装或在镜像构建阶段安装项目。

---

## 四、 启动 PostgreSQL

### 4.1 `compose.yaml`

下面是本地开发环境示例。生产环境应使用独立密钥、持久化存储、备份和访问控制。

项目根目录创建 compose.yaml:

```yaml
services:
  db:
    image: postgres:17
    container_name: fastapi-postgres
    restart: unless-stopped
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: change_me
      POSTGRES_DB: app_db
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app -d app_db"]
      interval: 5s
      timeout: 5s
      retries: 10

volumes:
  postgres_data:
```

- 启动:

  ```bash
  docker compose up -d db # 启动
  docker compose ps # 查看状态:
  docker compose logs -f db #
  ```

### 4.2 环境变量

- `.env`:

  ```dotenv
  DATABASE_URL=postgresql+asyncpg://app:change_me@localhost:5432/app_db
  ```

- `.env.example`:

  ```dotenv
  DATABASE_URL=postgresql+asyncpg://app:change_me@localhost:5432/app_db
  ```

  这里使用的是 SQLAlchemy 的异步数据库 URL: `postgresql+asyncpg://`

* 含义:
  - postgresql: 数据库类型。
  - asyncpg: 使用的数据库驱动。
  - app: 数据库用户名。
  - change_me: 数据库用户对应的密码。
  - localhost:5432: 数据库地址。
  - app_db: 数据库名称。

* 注意:
  - FastAPI 在宿主机运行时，通常连接 `localhost:5432`。
  - FastAPI 如果也运行在 Compose 网络内，连接地址应使用`db:5432`，而不是 `localhost:5432`。
  - `.env` 不应提交到 Git；真实密码应通过部署平台的 Secret 或 环境变量注入。

---

## 五、 第二步: 配置管理 Config

文件: `src/app/core/config.py`:

```python
from functools import lru_cache

from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    database_url: str

    model_config = SettingsConfigDict(
        env_file=".env",
        env_file_encoding="utf-8",
        extra="ignore",
    )


@lru_cache
def get_settings() -> Settings:
    return Settings()


settings = get_settings()
```

- 这里涉及三个知识点:
  1. BaseSettings: 从环境变量或 .env 加载配置。
  2. SettingsConfigDict: 定义配置加载规则。
  3. lru_cache: 避免反复创建 Settings 实例。

- 为什么能避免反复创建
  1. 用 `rom config import settings` 不同文件导入
     - ❗同一个 Python 进程里，一个模块只会被完整执行一次，之后无论多少个文件 import 它，都是直接拿缓存
     - 在模块加载时就已经执行了一次，并且把返回的实例赋值给了全局变量 settings。所以，只要其他文件都这样导入, 就不会反复创建实例；
     - 这种情况下，加不加 @lru_cache 效果确实差不多。

  2. 在实际的 FastAPI 项目中，我们通常不会（也不推荐）到处去 `from config import settings`，而是会配合 FastAPI 的依赖注入系统 (Depends) 来使用。
     - 依赖注入的标准写法是把**函数名**传给 Depends，
     - Depends(get_settings) 的意思是: 每次有请求打到这个接口时，FastAPI 都会去调用一次 get_settings() 函数。
     - 这种情况下，加 @lru_cache，初次请求“创建实例并存入缓存”。后面请求直接返回实例，不执行函数体，不读磁盘，不建新对象。

- 后续可以继续扩展:

  ```pythion
  class Settings(BaseSettings):
      database_url: str
      secret_key: str
      debug: bool = False
  ```

生产环境不要将真实密码提交到 Git。

- 这里使用 `pydantic-settings` 读取环境变量。环境变量通常优先于 `.env`文件中的同名值。

---

## 六、 第三步: SQLAlchemy 数据库基础设施

这是整个集成的核心。

需要理解四个对象:

| 对象            | 作用                     |
| --------------- | ------------------------ |
| DeclarativeBase | ORM 模型基类             |
| MetaData        | 管理表结构元数据         |
| AsyncEngine     | 数据库连接与连接池管理   |
| AsyncSession    | 执行数据库操作和管理事务 |

### 6.1 声明 Base 与命名约定

文件: `src/app/database/base.py`:

```python
from sqlalchemy import MetaData
from sqlalchemy.orm import DeclarativeBase


NAMING_CONVENTION = {
    "ix": "ix_%(table_name)s_%(column_0_name)s",
    "uq": "uq_%(table_name)s_%(column_0_name)s",
    "ck": "ck_%(table_name)s_%(constraint_name)s",
    "fk": "fk_%(table_name)s_%(column_0_name)s_%(referred_table_name)s",
    "pk": "pk_%(table_name)s",
}


class Base(DeclarativeBase):
    metadata = MetaData(naming_convention=NAMING_CONVENTION)
```

- 命名约定让约束和索引拥有稳定名称，便于 Alembic在不同数据库环境中生成可预测的迁移操作。尤其是外键、唯一约束和检查约束，建议从项目开始就统一命名。

- 为什么要定义 Base？

  因为所有 SQLAlchemy ORM 模型都需要继承它:

  ```python
    class User(Base):
      ...
  ```

  Base 的 metadata 会收集所有 ORM 模型对应的表结构信息。

  例如: `Base.metadata.tables`可以获取已注册的表结构。这也是 Alembic 自动生成迁移时需要使用的数据。

### 6.2 创建 AsyncEngine 与 Session 工厂

- 概念关系:

  ```text
  AsyncEngine
      |
      | 管理连接池、创建连接
      v
  AsyncConnection
      |
      | Session 在其上执行 ORM 操作
      v
  AsyncSession
      |
      +-- add()
      +-- execute()
      +-- flush()
      +-- commit()
      +-- rollback()
  ```

  - `AsyncEngine` 通常是每个应用进程共享一个。
  - `AsyncSessionFactory` 是创建 Session 的工厂。
  - `AsyncSession` 是一次业务操作/请求使用的工作单元，不应在多个并发请求之间共享。
  - `expire_on_commit=False` 可避免提交后访问已过期 ORM 属性时触发隐式加载；它不意味着数据永远是最新的。

- 文件: `src/app/database/session.py`:

  ```python
  from sqlalchemy.ext.asyncio import (
      AsyncSession,
      async_sessionmaker,
      create_async_engine,
  )

  from app.core.config import settings


  engine = create_async_engine(
      settings.database_url,
      echo=False,
      pool_pre_ping=True,
  )

  AsyncSessionFactory = async_sessionmaker(
      bind=engine,
      class_=AsyncSession,
      expire_on_commit=False,
  )
  ```

1. AsyncEngine: `engine = create_async_engine(...)`

   负责:
   - 管理数据库连接池。
   - 创建数据库连接。
   - 管理底层数据库方言和驱动。
   - 提供异步数据库访问能力。

2. AsyncSessionFactory: `AsyncSessionFactory = async_sessionmaker(...)`

   负责创建 AsyncSession。

3. AsyncSession: `async with AsyncSessionFactory() as session:`

   负责:
   - 执行 SQL。
   - ORM 对象管理。
   - 事务管理。
   - 数据库查询。

4. 这里不要把 Engine 和 Session 混为一谈。

   Engine 管理连接，Session 管理一次数据库交互中的对象和事务状态。

### 6.3 FastAPI Session 依赖

文件: `src/app/database/dependencies.py`:

```python
from collections.abc import AsyncGenerator

from sqlalchemy.ext.asyncio import AsyncSession

from app.database.session import AsyncSessionFactory


async def get_db() -> AsyncGenerator[AsyncSession, None]:
    async with AsyncSessionFactory() as session:
        yield session
```

这个函数使用 FastAPI 的依赖注入机制。后续路由可以这样使用: `db: AsyncSession = Depends(get_db)`

- 执行流程:

```text
HTTP Request
     │
     ▼
FastAPI Depends(get_db)
     │
     ▼
创建 AsyncSession
     │
     ▼
注入路由函数
     │
     ▼
执行数据库操作
     │
     ▼
  请求结束
     │
     ▼
关闭 AsyncSession
```

注意: 这里仅负责 Session 的创建与关闭，不自动提交业务事务。事务提交由 Service 层负责。

事务应该由明确的业务边界管理，避免某个查询依赖或异常处理逻辑意外提交数据。

---

## 七、 第四步: 定义 ORM 模型（ORM 模型）

创建用户模型。

- 文件: `src/app/models/user.py`:

  ```python
  from datetime import datetime

  from sqlalchemy import DateTime, String, func
  from sqlalchemy.orm import Mapped, mapped_column

  from app.database.base import Base


  class User(Base):
      __tablename__ = "users"

      id: Mapped[int] = mapped_column(primary_key=True)

      username: Mapped[str] = mapped_column(
          String(50),
          unique=True,
          nullable=False,
      )

      email: Mapped[str] = mapped_column(
          String(255),
          unique=True,
          nullable=False,
      )

      created_at: Mapped[datetime] = mapped_column(
          DateTime(timezone=True),
          server_default=func.now(),
          nullable=False,
      )
  ```

- 文件: `src/app/models/__init__.py`:

  ```python
  from app.models.user import User

  __all__ = ["User"]
  ```

- 为什么要在 `models/__init__.py` 导入 `User`模型？

  因为 SQLAlchemy 的 Base 不会自动扫描项目目录中的所有模型。Alembic Autogenerate 读取的是`Base.metadata`。

  只有模型模块被导入、模型类完成注册，表结构(模型对应的 Table) 才会注册到: `Base.metadata` 中。

例:

```python
from app.database.base import Base
from app.models import User

print(Base.metadata.tables.keys())
```

结果: `dict_keys(['users'])` 这对 Alembic 非常重要。

---

## 八、第五步: Alembic 初始化与配置

- 到这里已经有了:
  - PostgreSQL 数据库。
  - SQLAlchemy Base。
  - SQLAlchemy Engine。
  - User Model。

现在让 Alembic 识别这些模型。

### 8.1 初始化（Alembic）异步迁移环境

`uv run alembic init --template async alembic`; 会生成 `alembic/` 目录和 `alembic.ini`。

1. alembic/目录:

   ```text
     alembic/
     ├── env.py
     ├── README
     ├── script.py.mako
     └── versions/
   ```

2. 配置 `alembic.ini`:

   ```ini
   [alembic]
   script_location = %(here)s/alembic
   prepend_sys_path = %(here)s/src
   path_separator = os
   ```

   不要把真实 数据库URL、密码 写进配置文件，我们直接在 env.py 中读取项目 Settings。

   这样可以统一管理数据库连接配置。

### 8.2 配置 `alembic/env.py`

❗这是整个 Alembic 集成最重要的一步。

下面是使用异步 SQLAlchemy Engine 的常见配置:

```python
import asyncio

from alembic import context
from sqlalchemy import pool
from sqlalchemy.ext.asyncio import async_engine_from_config

from app.core.config import settings
from app.database.base import Base
from app.models import User  # noqa: F401


config = context.config

# SQLAlchemy ORM 元数据
target_metadata = Base.metadata


def run_migrations_offline() -> None:
    """离线模式: 生成 SQL，不直接连接数据库。"""
    context.configure(
        url=settings.database_url,
        target_metadata=target_metadata,
        literal_binds=True,
        dialect_opts={"paramstyle": "named"},
        compare_type=True,
    )

    with context.begin_transaction():
        context.run_migrations()


def do_run_migrations(connection) -> None:
    """使用同步迁移接口执行迁移。"""

    context.configure(
        connection=connection,
        target_metadata=target_metadata,
        compare_type=True,
    )

    with context.begin_transaction():
        context.run_migrations()


async def run_migrations_online() -> None:
     """在线模式: 异步连接数据库。"""

    connectable = async_engine_from_config(
        {
            "sqlalchemy.url": settings.database_url,
        },
        prefix="sqlalchemy.",
        poolclass=pool.NullPool,
    )
    # 等价下面
    #  connectable = create_async_engine(
    #     settings.database_url,
    #     poolclass=pool.NullPool,
    # )

    async with connectable.connect() as connection:
        await connection.run_sync(do_run_migrations)

    await connectable.dispose()


if context.is_offline_mode():
    run_migrations_offline()
else:
    asyncio.run(run_migrations_online())
```

- 重点解释:
  1. `target_metadata = Base.metadata`: 告诉 Alembic当前代码中的目标结构。
     - 告诉 Alembic: 当前 SQLAlchemy 模型所描述的 数据库结构 在哪里。这是自动生成迁移的基础。

  2. `from app.models import User`: 确保模型模块已导入并注册到 metadata。
     - 只有当模型类被 Python 解释器实际"加载"过，它继承 Base 的时候，才会把自己注册进 Base.metadata 里。
     - 这行的作用就是触发这个注册过程

  3. `compare_type=True`: 让 Autogenerate 尝试检测列类型变化。
     - 允许自动检测字段类型变化。
     - 例: `username: Mapped[str] = mapped_column(String(50))`修改为: `username: Mapped[str] = mapped_column(String(100))`; Autogenerate 可以检测到这个变化并生成候选迁移。

  4. `async_engine_from_config()`: 从配置创建异步 Engine。
  5. `connection.run_sync()`: 在异步连接上下文中执行 Alembic所需的同步迁移回调。
     - 这是一个重要的异步适配机制。
     - SQLAlchemy 的异步 Engine 提供异步连接，但 Alembic 的迁移执行 API 仍然以同步形式运行。
     - run_sync() 允许在异步连接环境中执行同步迁移逻辑。
     - 因此: **异步数据库驱动不意味着 Alembic 的迁移脚本需要全部写成 async def**。迁移文件中的 upgrade() 和 downgrade() 仍然通常是同步函数。

  6. `asyncio.run()`: Alembic CLI 作为独立命令运行时创建事件循环。

Alembic 迁移文件中的 `upgrade()` 和 `downgrade()`通常仍然是同步函数。不要把它们误写成普通业务代码里的 `async def`。

> 如果在已经运行的事件循环内部嵌入式调用 Alembic，不能直接照搬`asyncio.run()`；需要单独设计调用方式。常规 CLI/CI 命令不属于这种情况。

---

## 九、 生成并执行第一次迁移

### 9.1 生成迁移脚本

`uv run alembic revision --autogenerate -m "create users"`

- Alembic 大致执行以下过程:

  ```text
  Base.metadata（Python 模型描述的表结构）
          |
          | 对比
          v
  PostgreSQL 实际存在的表结构
          |
          v
  生成候选 Migration Script（生成结构变化的候选操作）
  ```

- 示例迁移文件大致如下:

```python
"""create users

Revision ID: xxxxxxxx
Revises:
"""

from alembic import op
import sqlalchemy as sa


revision = "xxxx_create_users"
down_revision = None
branch_labels = None
depends_on = None


def upgrade() -> None:
    op.create_table(
        "users",
        sa.Column("id", sa.Integer(), nullable=False),
        sa.Column("username", sa.String(length=50), nullable=False),
        sa.Column("email", sa.String(length=255), nullable=False),
        sa.Column(
            "created_at",
            sa.DateTime(timezone=True),
            server_default=sa.text("now()"),
            nullable=False,
        ),
        sa.PrimaryKeyConstraint("id", name="pk_users"),
        sa.UniqueConstraint("email", name="uq_users_email"),
        sa.UniqueConstraint("username", name="uq_users_username"),
    )


def downgrade() -> None:
    op.drop_table("users")
```

实际生成内容取决于 Alembic、SQLAlchemy、数据库当前状态和命名约定，以上仅展示结构示意。

❗**Autogenerate 不保证发现所有数据库变化**。 特别是部分约束、特殊索引、视图、触发器等，需要人工处理。

### 9.2 人工审查迁移脚本

Autogenerate 不是"自动保证正确"。提交前检查:

- 是否误删了表、列、索引或约束？
- 列类型、长度、nullable 是否正确？
- 默认值应该是 Python `default` 还是数据库端 `server_default`？
- 新增非空列时，已有数据如何处理？
- 是否需要数据迁移？
- 是否存在锁表或长时间重写表的风险？
- downgrade 是否符合团队的回滚策略？

特别注意: 列重命名可能被识别为"删除旧列 + 新增新列"，这可能导致数据丢失。重命名应人工修改为合适的`op.alter_column()`。

### 9.3 执行迁移

```bash
uv run alembic upgrade head
```

- 执行成功后，PostgreSQL 中会出现:

  ```bash
  app_db
  ├── users # 业务表。
  └── alembic_version # 迁移版本记录表
  ```

  1. `alembic_version` 的作用: Alembic 会在目标数据库中维护 `alembic_version` 表，记录当前应用到的revision。

  它不是业务数据版本，也不是 SQLAlchemy模型快照，而是迁移历史中的位置标记。

- 常用命令:

  ```bash
  # 查看当前数据库 revision
  uv run alembic current

  # 查看迁移历史
  uv run alembic history

  # 查看当前 head
  uv run alembic heads

  # 升级到最新
  uv run alembic upgrade head

  # 回退一个 revision
  uv run alembic downgrade -1

  # 生成空迁移（适合手写特殊 DDL 或数据迁移）
  uv run alembic revision -m "custom migration"

  # 生成 SQL，不直接执行
  uv run alembic upgrade head --sql
  ```

  `--sql` 是离线模式: 生成 SQL 脚本，供审查或交给 DBA执行。它不等于已经修改了数据库。

---

## 十、第六步: Pydantic Schema

SQLAlchemy Model 和 Pydantic Schema 要分开。

文件: `src/app/schemas/user.py`:

```python
from datetime import datetime

from pydantic import BaseModel, ConfigDict, EmailStr


class UserCreate(BaseModel):
    username: str
    email: EmailStr


class UserRead(BaseModel):
    id: int
    username: str
    email: EmailStr
    created_at: datetime

    # 默认读到的是: ORM对象，不能转为字典；
    # 配置后，直接访问它的属性（obj.id、obj.username...）来取值。 相当于Pydantic帮我们 转换为 字典
    model_config = ConfigDict(from_attributes=True)
```

如果使用 `EmailStr`，需要安装 Pydantic 对应的 email 校验依赖: `uv add email-validator`；

- Schema 和 ORM Model 不应混为一谈:
  - ORM Model 面向数据库映射。
  - Pydantic Schema 面向 API 输入输出。
  - 两者字段可以不同，生命周期和演进节奏也可以不同。

---

## 十一、 第七步: Repository: 封装数据访问

这里开始进入真正的后端分层开发。
文件: `src/app/repositories/user.py`:

```python
from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession

from app.models.user import User
from app.schemas.user import UserCreate


class UserRepository:
    @staticmethod
    async def create(db: AsyncSession,data: UserCreate,) -> User:
        user = User(username=data.username,email=str(data.email),)

        db.add(user)
        await db.flush()
        await db.refresh(user)

        return user

    @staticmethod
    async def get_by_id(db: AsyncSession,user_id: int,) -> User | None:
        result = await db.execute(
            select(User).where(User.id == user_id)
        )
        return result.scalar_one_or_none()

    @staticmethod
    async def list_users( db: AsyncSession,) -> list[User]:
        result = await db.execute(
            select(User).order_by(User.id)
        )
        return list(result.scalars().all())
```

- 这里重点理解:
  - `db.add(user)`: 将 ORM 对象加入 Session 管理。
  - `await db.flush()`: 将当前待执行操作发送到数据库，但不提交事务。
  - `await db.refresh(user)`: 重新从数据库加载对象数据。

- 为什么不是直接 commit()？

  因为 Repository 不应该擅自决定业务事务的边界。

- 这里使用 `flush()` 而不是 `commit()`:
  - `flush()` 将当前 Session 中的变更发送到数据库事务，但不提交事务【此时 其他人不可见，可撤回】。
  - `commit()` 提交事务，使事务中的变更持久化【此时 所有人都可见，不可撤回】。
  - Repository 不擅自提交，事务控制权留给上层业务用例。

`refresh()` 用于重新从数据库加载对象属性。对于支持 `RETURNING`的数据库和驱动，部分服务端生成值可能已经返回；是否需要显式 refresh 可根据模型和驱动行为决定。

---

## 十二、 Service: 管理业务事务

文件: `src/app/services/user.py`:

```python
from sqlalchemy.ext.asyncio import AsyncSession

from app.repositories.user import UserRepository
from app.schemas.user import UserCreate


class UserService:
    @staticmethod
    async def create_user(db: AsyncSession,data: UserCreate,):
        async with db.begin():
            user = await UserRepository.create(db, data)

        return user

    @staticmethod
    async def list_users(db: AsyncSession):
        return await UserRepository.list_users(db)
```

- 这里最重要的是: `async with db.begin():` 它管理一个数据库事务:
  - 正常退出: 自动提交【commit()】。
  - 发生异常: 自动回滚【rollback()】。

  因此，Repository 负责具体数据库操作，Service 负责业务流程和事务边界。这是一种很适合中大型项目的职责划分。

- 事务过程:

  ```text
  async with db.begin()
          |
          v
       开始事务
          |
          v
  Repository 执行 SQL / flush
          |
          +---- 正常退出 ----> COMMIT
          |
          +---- 异常退出 ----> ROLLBACK
  ```

  **非常重要: 一个业务操作应有清晰、唯一的事务所有者。**

  ❗在 SQLAlchemy 2.0 中，`AsyncSession` 默认开启了 **autobegin（自动开启事务）** 机制。  
  这意味着，只要你执行了任何数据库语句（哪怕是简单的 `SELECT` 查询），Session 就会自动进入一个事务中。  
  如果你在已经触发了 autobegin 的情况下，再显式调用 `db.begin()`，就会直接抛出 `InvalidRequestError: A transaction is already begun on this Session` 错误

- 处理原则:
  1. 明确事务由 Service、Unit of Work 或请求层中的哪一层负责。
  2. 不要在 Repository、Service、Dependency 三层重复`begin()`/`commit()`。
  3. 如果业务需要先读后写，应把读写都放在同一个事务边界内，或采用团队统一的事务管理模式。
  4. 对简单只读查询，可以使用 Session 自动开始的事务，并在请求结束时关闭 Session；若需显式结束，也应由统一策略处理。

---

## 十三、 第八步: FastAPI Router

`src/app/api/routes/users.py`:

```python
from typing import Annotated

from fastapi import APIRouter, Depends, HTTPException
from sqlalchemy.exc import IntegrityError
from sqlalchemy.ext.asyncio import AsyncSession

from app.database.dependencies import get_db
from app.schemas.user import UserCreate, UserRead
from app.services.user import UserService
from app.repositories.user import UserRepository


router = APIRouter(prefix="/users", tags=["users"])

DbSession = Annotated[AsyncSession, Depends(get_db)]


@router.post("", response_model=UserRead, status_code=201)
async def create_user(
    data: UserCreate,
    db: DbSession,
):
    try:
        return await UserService.create_user(db, data)
    except IntegrityError as exc:
        # 生产项目应进一步识别具体约束，区分 username/email 冲突等情况。
        raise HTTPException(status_code=409,detail="User already exists",) from exc


@router.get("", response_model=list[UserRead])
async def list_users(db: DbSession):
    return await UserRepository.list_users(db)


@router.get("/{user_id}", response_model=UserRead)
async def get_user(user_id: int, db: DbSession):
    user = await UserRepository.get_by_id(db, user_id)

    if user is None:
        raise HTTPException(status_code=404, detail="User not found")

    return user
```

- 注意:
  - `IntegrityError`: 可能来自多种约束，不应在复杂业务中一律返回同一个错误信息；可检查数据库约束名并映射为明确错误。
  - 发生数据库错误后，当前事务通常已经失败。这里异常从 `db.begin()` 退出时会回滚。
  - 对外响应不要泄露 SQL、连接串、数据库内部异常详情。

- 这里体现了 FastAPI 的核心能力: `Depends(get_db)`
  FastAPI 自动负责:
  1. 调用 get_db()。
  2. 创建 AsyncSession。
  3. 将 Session 注入路由。
  4. 请求结束后完成依赖清理。

  路由不需要知道 Engine 是如何创建的，也不需要知道数据库连接池如何管理。这就是依赖注入的价值。

---

## 十四、 第九步: FastAPI 应用入口与生命周期

文件: `src/app/main.py`:

```python
from contextlib import asynccontextmanager

from fastapi import FastAPI

from app.api.routes.users import router as users_router
from app.database.session import engine


@asynccontextmanager
async def lifespan(app: FastAPI):
    yield
    await engine.dispose()


app = FastAPI(
    title="FastAPI Database Demo",
    lifespan=lifespan,
)

app.include_router(
    users_router,
    prefix="/api/v1",
)
```

Engine 在进程生命周期内复用，应用关闭时释放连接池。

**不要默认在每个 FastAPI worker 启动时执行 `alembic upgrade head`。** 多worker、多实例可能同时执行迁移，也会让应用启动依赖 DDL权限。迁移应作为独立部署步骤执行。

- 这里使用 FastAPI 的 Lifespan 管理应用生命周期。
  1. 启动时:
     - 初始化应用生命周期。
     - 数据库 Engine 已经可以供依赖使用。

  2. 关闭时: `await engine.dispose()`释放连接池资源。

  注意: 这里没有在应用启动时自动执行 Alembic 迁移。数据库迁移应该由独立部署步骤负责。

---

## 十五、 启动与验证

按照以下顺序执行。

### 15.1 启动服务

1. 启动数据库: `docker compose up -d db`
2. 执行数据库迁移

   ```bash
   uv run alembic revision --autogenerate -m "create users"

   uv run alembic upgrade head
   ```

3. 启动 FastAPI

   ```bash
   uv run uvicorn app.main:app --app-dir src --reload
   ```

   `uv run uvicorn app.main:app --reload`

   如果已经通过 `uv sync` 安装了当前项目，也可以根据项目的包配置使用正常模块导入方式运行。
   1. 因为项目采用 src 布局，如果没有安装当前项目，可以指定: `uv run uvicorn app.main:app --app-dir src --reload`
   2. 另一种方式是在 `pyproject.toml `配置项目构建后，通过: `uv sync`安装当前项目，再正常导入 app 包。

   对于长期维护的项目，更推荐配置标准的构建系统并使用可编辑安装，而不是长期依赖 --app-dir。

### 15.2 打开 Swagger 文档 `http://127.0.0.1:8000/docs`

### 15.3 测试接口

1. 创建用户:

   ```http
   POST /api/v1/users
   Content-Type: application/json

   {
     "username": "zhangsan",
     "email": "zhangsan@example.com"
   }

   # == 预期响应: ==
   {
     "id": 1,
     "username": "zhangsan",
     "email": "zhangsan@example.com",
     "created_at": "2026-12-23T..."
   }
   ```

2. 查询用户:

   ```http
   GET /api/v1/users
   # == 预期返回 ==
   [
      {
       "id": 1,
       "username": "zhangsan",
       "email": "zhangsan@example.com",
       "created_at": "2026-12-23T..."
      }
   ]
   ```

---

## 十六、 模型变更的标准工作流

假设给 User 增加 `is_active` 字段:

1. 第一步: 修改 ORM 模型

   ```python
   is_active: Mapped[bool] = mapped_column(
       default=True,
       server_default="true",
       nullable=False,
   )
   ```

2. 第二步: 生成迁移

   ```bash
   uv run alembic revision --autogenerate -m "add user is_active"
   ```

3. 第三步: 审查迁移文件

   重点确认:
   - 新列类型和默认值正确。
   - 对已有数据是否安全。
   - 是否会导致长时间锁表。
   - downgrade 是否符合预期。

4. 第四步: 在开发数据库执行

   ```bash
   uv run alembic upgrade head
   ```

5. 第五步: 测试应用

   验证 API、ORM 查询和数据库实际结构。

6. 第六步: 提交代码

   通常需要同时提交:
   - ORM Model 变更。
   - Alembic revision 文件。
   - 相关业务代码和测试。

   不要只提交模型变更而遗漏迁移脚本。

这样就完成了: **修改 Model → 生成 Migration → 检查 Migration → 更新 PostgreSQL**。这就是 SQLAlchemy 与 Alembic 最核心的协作方式。

---

## 十七、完整运行流程

- 创建用户的完整调用链

  ```text
  Client: POST /api/v1/users
     │
     ▼
  FastAPI Router: 接收请求、Schema 校验、Depends
     │
     ▼
  Service: 业务逻辑、事务管理
     │
     ▼
  Repository: SQLAlchemy ORM 操作
     │
     ▼
  PostgreSQL: 执行 SQL、事务提交、存储数据
     │
     ▼
  Pydantic UserRead: 将 ORM 对象转换为 JSON 响应
  ```

- Alembic 在另外一条独立链路中工作:

  ```text
  SQLAlchemy Model
         │
         ▼
  Base.metadata
         │
         ▼
  Alembic Autogenerate
         │
         ▼
  Migration Script
         │
         ▼
  Alembic Upgrade
         │
         ▼
  PostgreSQL DDL
         │
         ▼
  alembic_version
  ```

- 两条链路最终共同维护一个数据库:
  - 一条负责业务数据的增删改查。
  - 一条负责数据库结构的升级和演进。

## 十八、 开发、测试、生产环境如何迁移

### 18.1 开发环境

开发人员修改模型后:

```text
修改 Model
   |
   v
alembic revision --autogenerate
   |
   v
人工审查 migration
   |
   v
alembic upgrade head
   |
   v
本地 PostgreSQL 更新
```

这一步只会修改命令连接到的数据库。若连接串指向远程数据库，就会修改远程数据库，因此执行前必须确认环境变量和目标地址。

### 18.2 CI/CD

推荐把迁移作为单独部署步骤:

```text
构建应用镜像
      |
      v
运行测试
      |
      v
部署前备份 / 检查
      |
      v
执行 alembic upgrade head
      |
      v
部署或滚动更新应用
      |
      v
健康检查
```

实际顺序应结合迁移是否向后兼容来决定。对于滚动部署，通常采用
Expand/Contract:

1.  **Expand**: 先增加兼容的新列/表/索引，避免破坏旧版本应用。
2.  部署能兼容新旧结构的应用版本。
3.  回填或迁移历史数据。
4.  确认旧代码不再依赖旧结构。
5.  **Contract**: 最后删除旧列、旧表或旧约束。

### 18.3 生产数据库权限

建议至少区分:

账号 权限

---

应用账号 业务所需的 SELECT/INSERT/UPDATE/DELETE
迁移账号 必要的 DDL 权限及迁移所需权限
DBA/运维账号 按组织规范拥有管理权限

不要让普通应用账号无条件拥有超级用户权限。

---

## 十九、 Autogenerate 的能力边界

Alembic Autogenerate 的工作方式是比较数据库当前结构与 SQLAlchemy metadata，并生成候选迁移。

它不是数据库结构的完整双向同步工具，也不能理解所有业务语义。

| 变更类型               | 自动检测能力             | 建议                   |
| ---------------------- | ------------------------ | ---------------------- |
| 新增表                 | 通常支持                 | 审查约束和索引         |
| 删除表                 | 通常支持                 | 特别检查是否误删       |
| 新增列                 | 通常支持                 | 检查默认值和 nullable  |
| 删除列                 | 通常支持                 | 检查数据是否需要保留   |
| 列类型变化             | 可检测一部分             | 检查类型转换和数据兼容 |
| 列重命名               | 通常无法可靠识别         | 人工改成 rename/alter  |
| 数据内容迁移           | 不会自动理解             | 手写数据迁移           |
| 视图、触发器、存储过程 | 取决于扩展和自定义比较器 | 通常需要手写或扩展     |
| 特殊索引/约束          | 取决于数据库和版本       | 审查生成结果           |

迁移文件是需要代码审查的基础设施代码，不应把 Autogenerate 当成无需检查的自动化操作。

---

## 二十、 测试建议

### 20.1 测试数据库隔离

- 使用独立测试数据库，不要让测试连接开发或生产库。
- 测试前执行迁移，确保测试结构与正式迁移一致。
- 每个测试或测试用例使用独立事务/清理策略。
- 并行测试时避免多个用例争用同一数据库状态。

### 20.2 测试范围

测试层 关注点

---

Model / Repository 查询、约束、flush、关系加载
Service 业务规则、事务提交和回滚
API 参数校验、状态码、响应结构
Migration 从空库升级、从旧 revision 升级、必要时测试 downgrade
集成测试 FastAPI + PostgreSQL + asyncpg 全链路

SQLite 不完全等价于 PostgreSQL。涉及 PostgreSQL
专有类型、索引、约束、事务行为时，集成测试应使用真实 PostgreSQL。

---

## 二十一、 常见问题排查

前面的代码是一个可扩展的基础实现，真正上线还需要考虑以下问题。

| 问题             | 建议                           |
| ---------------- | ------------------------------ |
| Session 生命周期 | 每个请求独立 Session           |
| Engine 生命周期  | 应用进程共享 Engine            |
| 事务管理         | Service 管理业务事务           |
| 数据库连接池     | 根据并发和数据库连接限制调整   |
| 数据库迁移       | 部署阶段独立执行               |
| 密码管理         | 环境变量或密钥管理系统         |
| SQL 日志         | 开发环境开启，生产环境谨慎开启 |
| 数据库权限       | 应用账号与迁移账号分离         |
| 数据备份         | 迁移前做好备份和恢复验证       |

1. 不要在每个请求中创建 Engine
   - 在应用进程中创建一次，所有请求共享 Engine。

2. 不要让每个 Worker 启动时执行迁移
   - 部署前检查 --> 执行迁移 --> 验证结果 --> 启动fastapi workers

3. Autogenerate 不能代替人工审核

4. 需要区分: 数据库结构迁移 与 数据迁移

### 21.1 Autogenerate 没有检测到模型

检查:

1. `env.py` 是否设置 `target_metadata = Base.metadata`。
2. 是否导入了所有模型模块。
3. 模型是否继承同一个 `Base`。
4. 是否连接到了预期数据库。
5. 是否误把目标表排除在 `include_object` 等过滤逻辑之外。

### 21.2 `NoSuchModuleError` 或驱动错误

检查 URL 是否包含正确驱动: `postgresql+asyncpg://...`

并确认安装了 `asyncpg`。

### 21.3 `connection refused`

检查:

```bash
docker compose ps
docker compose logs db
```

确认 PostgreSQL 已启动、端口映射正确、连接主机名正确。

### 21.4 `A transaction is already begun on this Session`

同一个 Session 已经通过查询或执行语句自动开启事务，又显式调用了`begin()`。统一事务所有权，把相关读写放在同一事务边界内，避免重复开启。

### 21.5 `Target database is not up to date`

数据库 revision 落后于迁移脚本目录的head，先确认迁移分支和目标数据库，再决定是否执行:
`uv run alembic upgrade head`

不要在不了解迁移分支状态时随意 stamp。

### 21.6 生产新增 NOT NULL 列失败

已有行没有该列的值。应设计默认值、分阶段迁移或数据回填，而不是简单地对大表直接新增不可空列。

---

## 二十二、 推荐的实际开发顺序

| 阶段 | 任务                        | 验收标准                |
| ---- | --------------------------- | ----------------------- |
| 1    | uv 项目与依赖               | `uv sync` 成功          |
| 2    | PostgreSQL                  | 容器健康，应用可连接    |
| 3    | SQLAlchemy Engine / Session | 可执行简单查询          |
| 4    | ORM Model                   | metadata 中存在目标表   |
| 5    | Alembic 环境                | Autogenerate 能检测模型 |
| 6    | 第一次迁移                  | 空数据库可升级到 head   |
| 7    | Schema / Repository         | 创建和查询用户成功      |
| 8    | Service / Transaction       | 成功提交，异常可回滚    |
| 9    | FastAPI Swagger 中 CRUD     | 可用                    |
| 10   | 测试与部署                  | CI 能验证迁移和 API     |

---

## 二十三、建议掌握的知识层级

Python 后端数据库技术学习路线

1. SQLAlchemy 基础
   - Engine、Connection、Session
   - DeclarativeBase、MetaData
   - Mapped、mapped_column
   - select、insert、update、delete

2. SQLAlchemy 进阶
   - AsyncSession
   - 事务管理
   - Relationship
   - Lazy Loading / Eager Loading
   - Connection Pool
   - ORM 与 Core

3. Alembic
   - env.py
   - target_metadata
   - Autogenerate
   - Revision Graph
   - Merge Revision
   - Schema Migration / Data Migration

4. PostgreSQL
   - 数据类型
   - 主键、外键、约束
   - 索引
   - 事务与锁
   - MVCC
   - EXPLAIN ANALYZE

5. FastAPI 集成
   - Depends
   - Lifespan
   - Session 生命周期
   - Repository / Service
   - 事务边界
   - 异常处理

6. 生产实践
   - 数据库连接池配置
   - 多环境配置
   - CI/CD 数据库迁移
   - RBAC
   - 数据库备份与恢复
   - PostgreSQL 主从与读写分离

## 二十四、 最重要的心智模型

```text
                开发期
   ORM Model ------------------+
       |                       |
       v                       v
 Base.metadata             Alembic env.py
       |                       |
       +------ Autogenerate ---+
                   |
                   v
             Migration Script
                   |
                   | upgrade
                   v
              PostgreSQL
                   ^
                   |
              SQLAlchemy
                   ^
                   |
FastAPI -> Service -> Repository
```

- 记住下面六句话:
  1. **FastAPI 管 HTTP，不管数据库结构迁移。**
  2. **SQLAlchemy Model 描述结构，不会自动改动数据库。**
  3. **Alembic 负责把结构变更保存成可审查、可追踪的迁移历史。**
  4. **Autogenerate 生成候选脚本，必须人工审查。**
  5. **Repository 管数据访问，Service 或 Unit of Work 统一管理事务。**
  6. **生产环境把 Migration 作为独立部署步骤，不要让每个 Web Worker 启动时自行迁移。**

### Alembic三种方案对比

| 维度            | Autogenerate | Alembic + 手写 SQL | 纯 SQL 文件    |
| --------------- | ------------ | ------------------ | -------------- |
| SQL 控制权      | 部分         | 完全               | 完全           |
| 自动生成        | 有           | 无                 | 无             |
| 版本管理        | 有           | 有                 | 自己实现       |
| 执行追踪        | 有           | 有                 | 自己实现       |
| 复杂迁移        | 需要修改     | 很适合             | 很适合         |
| PostgreSQL 特性 | 需要审核     | 很适合             | 很适合         |
| 自主可控性      | 较高         | 很高               | 很高           |
| 维护成本        | 中           | 中                 | 取决于自建机制 |

1. 纯 ‘Autogenerate’
   - 执行 `alembic revision --autogenerate -m "add nickname and phone"`，
   - 生成完整 Migration

2. Alembic + 手写 SQL
   - 执行`alembic revision -m "add nickname and phone"`,
   - 生成 Migration 模板
   - 自己编写SQL

🔥新建走 「纯 Autogenerate」，修改、删除走 「 Alembic + 手写 SQL 」
