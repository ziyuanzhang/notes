# SQLAlchemy 2.0 概览

- QLAlchemy 是 Python 的数据库工具包，包含两个核心部分：
  - Core（核心工具集）：负责 SQL 构建、数据库连接、SQL 执行、类型和结构定义（MetaData 是核心）。
  - ORM（对象关系映射）：负责 Python 对象与数据库表之间的映射、对象状态管理和持久化。

    除此之外，还有：

  - Dialect（方言层）：适配不同数据库。
  - DBAPI（驱动层）：负责底层数据库通信。
  - Extensions（扩展）：提供异步、混合属性、自定义编译等增强能力。

- 一句话总结：

  SQLAlchemy = Core（数据库基础操作）+ ORM（对象关系映射）+ Extensions（扩展能力），通过 Dialect 适配数据库，并借助 DBAPI Driver 完成底层通信。

<img src="./img/SQLAlchemy2.0_架构分层结构.png" alt="架构分层结构" />

## 一、两大核心模块

### 1.1 Core（核心工具集） -- 导入路径： sqlalchemy

提供 SQL 表达式语言、数据库结构定义、连接管理和执行能力。

| 组成           | 主要对象                                     | 用途                  |
| -------------- | -------------------------------------------- | --------------------- |
| SQL Expression | select()、insert()、update()、delete()       | 构建 SQL表达式        |
| Schema         | `MetaData`、Table、Column、ForeignKey、Index | 定义与管理 数据库结构 |
| Types          | Integer、String、DateTime                    | 定义数据类型          |
| Engine         | create_engine()、Engine                      | 创建和管理数据库引擎  |
| Connection     | Connection                                   | 数据库连接与 SQL 执行 |
| Pool           | QueuePool、NullPool                          | 数据库连接池          |
| Transaction    | Transaction                                  | 事务管理              |
| SQL Functions  | func、cast、case                             | SQL 函数及表达式      |

- 特点：
  - Schema 中心。
  - 命令式编程。
  - 更接近原生 SQL。
  - 可以脱离 ORM 独立使用。

- MetaData、Table、Column 三者要放在一起理解：
  - MetaData：管理一组数据库结构。
  - Table：代表一张数据库表。
  - Column：代表表中的一列。

### 1.1.1 MetaData：数据库元数据

1. Metadata（元数据）：描述数据库的数据；
   - 不是用户数据。
   - 不是表里的数据。
   - 而是：描述数据库结构的数据。

`MetaData` 属于 `sqlalchemy.schema`，是 SQLAlchemy Core 的重要组成部分，也是整个 SQLAlchemy 的基础设施。
它并非独立分区，而是 Core 层的核心枢纽。

MetaData 不存储数据库业务数据，而是集中管理 Python 中的数据库结构定义，是 SQLAlchemy Core Schema 体系的核心枢纽，也是 ORM 声明式模型与数据库表结构之间的重要基础设施。

```text
SQLAlchemy
    │
    └── Core
          │
          └── Schema（数据库结构定义）
                │
                ├── MetaData  # 核心容器：数据库结构的"注册中心"与"蓝图"
                ├── Table  # 表对象：定义单张表的结构
                ├── Column  # 列对象：定义字段名、数据类型、约束等
                ├── ForeignKey  # 外键：定义表与表之间的关联关系
                └── Index   # 索引：优化查询性能
```

- 本质定位
  1. `MetaData` 是数据库 Schema 对象的集合与管理容器，用于集中注册、组织和管理 Python 中定义的数据库结构信息。
  2. 本质上，它是一个**数据库结构的注册与管理容器**，以 Table 为核心组织单位，通过 Table 间接管理 Column、ForeignKey、Constraint、Index 等结构对象。
  3. 需要明确的是：`MetaData` 管理 `Table` 对象，但它本身**不是数据库中的一张表**，也不直接保存数据库记录。

- 核心职责

  | 职责       | 说明                                                           |
  | ---------- | -------------------------------------------------------------- |
  | 注册表对象 | 所有 Table 都挂载到某个 MetaData 实例下                        |
  | 表结构关联 | 管理表之间的外键等结构信息                                     |
  | 批量建表   | metadata.create_all(engine) 按外键依赖顺序自动建表             |
  | 批量删表   | metadata.drop_all(engine) 按依赖倒序删除                       |
  | 表结构反射 | 配合 Table(..., autoload_with=engine) 从已有数据库反向读取结构 |
  | 命名规范   | 通过 naming_convention 统一约束命名，解决跨数据库兼容问题      |

- 注意事项
  - MetaData 管理的是 Python 内存中的数据库结构对象，不是数据库中的实际数据。
  - MetaData 本身不是数据库表，也不直接保存业务记录。
  - create_all() 负责创建缺失的表，不负责修改已有表结构，数据库结构变更通常交给 Alembic 管理。
  - MetaData 不仅可以用于 SQLAlchemy Core，也可以作为 ORM 声明式模型的底层元数据管理对象。

MetaData 是 SQLAlchemy Core Schema 体系的核心管理容器，负责集中组织和管理数据库结构定义，并为 Core 与 ORM 提供统一的元数据基础。
MetaData 是 SQLAlchemy Core 中**数据库结构定义的注册中心与操作入口**； 它既是所有 Table 对象的挂载容器，也是建表、删表、反射等结构级操作的统一入口。

### 1.2 ORM（对象关系映射）-- 导入路径： sqlalchemy.orm

构建在 Core 之上，提供对象关系映射和对象持久化能力。

| 组成            | 主要对象                     | 用途                        |
| --------------- | ---------------------------- | --------------------------- |
| Declarative     | DeclarativeBase              | 声明式模型基类              |
| Mapping         | Mapped、mapped_column()      | Python 属性与数据库字段映射 |
| Relationship    | relationship()               | 定义表之间的关系            |
| Session         | Session 管理                 | ORM 对象和事务              |
| Session Factory | sessionmaker                 | 创建 Session                |
| Loading         | joinedload()、selectinload() | 关联数据加载                |
| Identity Map    | Session 内部机制             | 对象身份管理                |
| Unit of Work    | Session 内部机制             | 跟踪变化并持久化            |

特点：

- 领域对象中心。
- 对象式编程。
- 自动跟踪对象变化。
- 提供对象关系管理和持久化机制。

## 二、扩展子包：sqlalchemy.ext

ext 是 Extension 的缩写，存放官方维护的扩展功能。

它们不是一个统一的执行层，而是针对不同需求提供的增强能力。

| 子模块               | 主要对象 / 功能                | 用途                              |
| -------------------- | ------------------------------ | --------------------------------- |
| ext.asyncio          | AsyncEngine、AsyncSession      | 异步数据库访问                    |
| ext.hybrid           | hybrid_property、hybrid_method | Python 属性和 SQL 表达式共用逻辑  |
| ext.compiler         | compiles                       | 自定义 SQL 编译规则               |
| ext.associationproxy | association_proxy              | 简化关联对象属性访问              |
| ext.automap          | automap_base                   | 根据已有数据库结构自动映射 ORM 类 |
| ext.mutable          | MutableDict、MutableList       | 跟踪可变对象内部修改              |
| ext.orderinglist     | ordering_list                  | 管理有序关联集合                  |
| ext.horizontal_shard | ShardedSession                 | ORM 水平分片                      |

另外：

- ext.asyncio：扩展 Core 和 ORM 的异步接口。
- ext.hybrid：扩展 ORM 属性表达能力。
- ext.compiler：扩展 SQL 编译能力。
- ext.mutable：扩展 ORM 对可变对象的跟踪能力。

因此，不能简单认为 ext 是依赖链上的一个层级。

## 三、方言层：sqlalchemy.dialects

方言层负责不同数据库之间的差异适配。

| 方言       | 导入路径                       | 适配数据库 |
| ---------- | ------------------------------ | ---------- |
| PostgreSQL | sqlalchemy.dialects.postgresql | PostgreSQL |
| MySQL      | sqlalchemy.dialects.mysql      | MySQL      |
| SQLite     | sqlalchemy.dialects.sqlite     | SQLite     |
| MSSQL      | sqlalchemy.dialects.mssql      | SQL Server |
| Oracle     | sqlalchemy.dialects.oracle     | Oracle     |

主要职责：

1. SQL 语法编译。
2. 数据类型适配。
3. 数据库特性适配。
4. 参数格式适配。
5. 查询结果处理。

## 四、驱动层：DBAPI

DBAPI 是 Python 数据库访问规范，SQLAlchemy 通过符合相应接口的驱动与数据库通信。

驱动通常需要单独安装，不属于 SQLAlchemy 本身。

| 数据库     | 驱动        | 类型        |
| ---------- | ----------- | ----------- |
| PostgreSQL | psycopg     | 同步 / 异步 |
| PostgreSQL | psycopg2    | 同步        |
| PostgreSQL | asyncpg     | 异步        |
| MySQL      | pymysql     | 同步        |
| MySQL      | mysqlclient | 同步        |
| SQLite     | sqlite3     | 同步        |
| MySQL      | aiomysql    | 异步        |

`postgresql+asyncpg://user:password@localhost/db`

拆解：

- `postgresql`：Dialect，数据库方言。
- `asyncpg`：Driver，异步数据库驱动。

## 五、其他重要模块

这些模块不属于 Core 和 ORM 的简单二级分类，但也是 SQLAlchemy 的重要组成部分。

| 模块               | 用途                       | 关注程度 |
| ------------------ | -------------------------- | -------- |
| sqlalchemy.schema  | 数据库表结构、约束、索引   | 重点     |
| sqlalchemy.types   | 数据类型系统               | 重点     |
| sqlalchemy.engine  | Engine、Connection、Result | 重点     |
| sqlalchemy.pool    | 连接池                     | 重点     |
| sqlalchemy.exc     | 异常体系                   | 重点     |
| sqlalchemy.event   | 事件监听机制               | 了解     |
| sqlalchemy.inspect | 对象及数据库结构检查       | 了解     |
| sqlalchemy.sql SQL | 表达式底层实现             | 进阶     |
| sqlalchemy.util    | 内部工具                   | 暂不深入 |

注意：这些很多是 Core 的组成模块 或 底层实现入口，并不是与 Core、ORM 平级的第三大核心体系。

## 六、最终知识地图

```bash
SQLAlchemy
│
├── 一、Core（核心工具集）
│   │
│   ├── SQL Expression
│   │   └── select / insert / update / delete
│   │
│   ├── Schema
│   │   └── MetaData / Table / Column / Constraint
│   │
│   ├── Types
│   │   └── Integer / String / DateTime / JSON
│   │
│   ├── Engine
│   │   └── Engine / Connection / Result
│   │
│   └── Pool
│       └── QueuePool / NullPool
│
├── 二、ORM（对象关系映射）
│   │
│   ├── Declarative
│   ├── Mapping
│   ├── Relationship
│   ├── Session
│   ├── Identity Map
│   └── Unit of Work
│
├── 三、Extensions（扩展）
│   │
│   ├── asyncio
│   ├── hybrid
│   ├── compiler
│   ├── associationproxy
│   ├── automap
│   └── mutable
│
├── 四、Dialect（方言）
│   │
│   ├── PostgreSQL
│   ├── MySQL
│   ├── SQLite
│   └── MSSQL
│
└── 五、DBAPI（外部驱动）
    │
    ├── asyncpg
    ├── psycopg
    ├── psycopg2
    ├── pymysql
    └── sqlite3
```
