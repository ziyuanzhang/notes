# DeepAgents-4.2-执行环境-后台

```bash
                                Deep Agent
                                    │
                              Agent Runtime
                        ┌───────────┴───────────┐
                        ▼                       ▼
              Execution Environment            。。。。
                        │
             ┌──────────┼───────────┐
             ▼          ▼           ▼
       localShell   Filesystem    Sandbox
                   （虚拟文件系统）
                        │
                        ▼
              Filesystem Middleware
                        │ 提供
                        ▼
        ┌───────────────┴───────────────┐
        │       filesystem tools        │
        │                               │
        │ ls / read_file / write_file   │
        │ edit / delete / glob / grep   │
        └───────────────┬───────────────┘
                        │ 操作通过 Backend 执行
                        ▼
                     Backend (Filesystem Tools 操作的实际数据 层适配器)
                        │
       ┌────────────────┼─────────────────┐
       ↓                ↓                 ↓
 StateBackend     FilesystemBackend   StoreBackend
 (当前 thread 的工作文件)               (长期记忆 / 共享文件)
       ↓                ↓                 ↓
 LangGraph State   本地真实磁盘       LangGraph Store
                                          ↓
                                     持久化存储实现(例 PostgreSQL)

 # Backend 不是“Filesystem Middleware 的下一层运行环境”
 # 也就是说：read_file() 并不直接决定“去哪里读文件”，而是通过 Backend 抽象决定数据落在哪里。
 # 1. Backend 决定 Agent 如何操作文件；
 # 2. State / Store 决定数据通过什么机制管理；
 # 3. 数据库等基础设施决定数据如何持久化。
 # -- 调用链是：Tool → Backend → 具体存储介质。 -------
 # Backend 是文件操作的适配器层，不是执行环境；
 # 执行环境是 Sandbox/LocalShell 的职责。
 # ======= 简化 =======================================================================
 Agent 想操作文件
      ↓
 filesystem tools
      ↓
 Backend
      ↓
 具体存储介质
# -------------------------------------------
 LLM
 │ tool call
 ↓
read_file("/workspace/a.py")
 │
 ↓
Filesystem Middleware
 │
 ↓
filesystem Tools
 │
 ↓
Backend.read("/workspace/a.py")
 │
 ├── StateBackend --> LangGraph State
 │
 ├── FilesystemBackend  --> 本地磁盘
 │
 ├── StoreBackend --> LangGraph Store  --> 底层持久化实现（可选）
 │
 └── CustomBackend --> 自定义存储介质(S3 / OSS / DB / NAS ...)
```

## Filesystem Tools 是什么？

| Tool         | 作用            |
| ------------ | --------------- |
| `ls`         | 查看目录        |
| `read_file`  | 读取文件        |
| `write_file` | 创建/写入文件   |
| `edit_file`  | 修改文件        |
| `delete`     | 删除            |
| `glob`       | 按模式搜索文件  |
| `grep`       | 搜索文件内容    |
| `execute`    | 执行 Shell 命令 |

## 一、Backend(后台)本质：文件操作适配器，不是执行环境

- Backend 不是 Agent 的「工具」，而是 Filesystem Tools 背后的「存储/执行实现」。
- 调用链是 Tool → Backend → 具体存储介质。
- read_file 本身不决定「去哪读」，是 Backend 抽象决定数据落在哪里。

`Agent 想操作文件 → filesystem tools → Backend → 具体存储介质`

- ❗ 三点分层（务必分清）：
  - ① Backend 决定 Agent 如何操作文件；
  - ② State / Store 决定数据用什么机制管理；
  - ③ 数据库等基础设施决定数据如何持久化。

❗ Tool API 不变，Backend 可以换。这是这篇文章最核心的架构思想。

## 二、Backend 家族

| Backend                  | 落地位置                            | 关键点                                              |
| ------------------------ | ----------------------------------- | --------------------------------------------------- |
| **StateBackend**（默认） | LangGraph State                     | 默认不碰真实磁盘；不同对话相互隔离                  |
| **StoreBackend**         | LangGraph Store（可→PostgreSQL 等） | 跨 thread 持久化；**namespace 决定谁能看到**        |
| **FilesystemBackend**    | 本地真实磁盘                        | `root_dir` 定根；`virtual_mode=True` 才能限制在根内 |
| **LocalShellBackend**    | = FilesystemBackend + execute       | 在真实机器执行命令(不隔离)                          |
| **Sandbox（Backend）**   | 隔离环境执行                        | = 能执行 + 隔离                                     |
| **CustomBackend**        | 自定义（S3/OSS/DB/NAS…）            | 实现 `BackendProtocol` 即可（面向接口/适配器模式）  |
| **CompositeBackend**     | 路由                                | 本质是 **Backend Router**                           |
| **ContextHubBackend**    | LangSmith Context Hub               | 把 Agent 的 filesystem 放进 Context Hub             |

1. StoreBackend 的 namespace 心智图（谁能看到）：

   ```bash
   Store ─┬─ user-A ─ memories
          ├─ user-B ─ memories
          └─ user-C ─ memories
   ```

2. StoreBackend vs CustomBackend
   - StoreBackend : 复用框架数据访问机制 → LangGraph Store（统一接口/namespace/键值）→ 具体 Store 实现
   - CustomBackend : 自己实现文件操作与存储适配 → 自定义读写逻辑 → 自选存储系统（S3/OSS/NAS/自有DB）

3. FilesystemBackend：真实磁盘

   ```bash
     FilesystemBackend(
         root_dir=".", # 项目根目录,
         virtual_mode=False # 1. 默认False: Agent 可通过路径操作触及 root 之外的内容。 2. 明确设置True: Agent只能在项目根目录下活动
     )
   ```

4. CompositeBackend: 本质就是 Backend Router

   ```text
   request path → CompositeBackend
                     ├── /memories/*  → StoreBackend
                     ├── /workspace/* → FilesystemBackend
                     └── 其他         → StateBackend（default）
   ```

### 勘误/澄清（原文易踩的坑）

- virtual_mode=True ≠ 真正 Sandbox：LocalShellBackend + virtual_mode=True 仍不能当沙箱，因为 Shell 本身可绕过文件路径限制。真正隔离要靠 Sandbox；
- Filesystem Tools 列表里的 execute 实为 Shell/Harness 能力，不属文件系统权限管控范围；
  - delete 删除目录更严格

## 三、为什么失败不允许直接 raise exception？

LLM 需要「**看**到工具失败」才能自行决定下一步，所以 Backend 的错误是 Agent Loop 的 **正常信息**，而不是把整个 Agent 打崩。

## 存储模型

```bash
                      Deep Agent
                           │
                           ▼
                    Agent Runtime
                           │
             ┌─────────────┴─────────────┐
             ▼                           ▼
       Runtime State               File Operations
             │                           │
      ┌──────┴──────┐             ┌──────┴──────┐
      ▼             ▼             ▼             ▼
 LangGraph     Checkpointer  StateBackend  StoreBackend
   State            │             │             │
      │             ▼             ▼             ▼
      │        Checkpoint      LangGraph     LangGraph
      │        Persistence       State         Store
      │
      └───────┐
              ▼
       State 中的文件数据
```

| 角色                   | 一句话                             |
| ---------------------- | ---------------------------------- |
| LangGraph State        | 运行时状态**数据本身**             |
| Checkpointer           | 保存/恢复这些数据的**机制**        |
| LangGraph Store        | **跨 thread** 的数据存取机制       |
| Backend                | Agent 操作文件的**抽象接口及实现** |
| 数据库/文件系统/云存储 | **底层存储设施**                   |

- Checkpoint Persistence 和 Deep Agents Backend 是两套独立的机制。
  - StateBackend 只是「把文件写进 State」，是否真正落盘取决于 Checkpointer 配置。
  - Backend → State（文件数据写到哪里）；
  - Checkpointer → State（图状态如何存/取）；
  - StoreBackend → Store（文件如何跨 thread 存取）。

  > 不要用 Backend 的持久化来推断 Checkpoint 的持久化，也不要用 Checkpointer 的存在来推断文件数据一定被保存。
