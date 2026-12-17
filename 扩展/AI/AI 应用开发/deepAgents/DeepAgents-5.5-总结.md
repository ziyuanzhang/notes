# DeepAgents-5.5-总结

## 优化（结构与表述优化）

1. 统一“四层”心智模型

   ```text
   L1 能力层：Tools（Custom / MCP / Built-in）
   L2 执行层：Backend（存哪里）+ Sandbox（在哪执行）+ Permission（能不能做）
   L3 上下文层：Input / Runtime / Compression / Isolation / Long-term Memory
   L4 知识层：Skills（怎么做）+ Retrieval（找知识）+ Memory（记住什么）
   ```

2. 把“Backend / Permission / Sandbox”三者的职责一句话钉死
   - Backend 决定“数据在哪、怎么读写”；
   - Permission 决定“能不能碰”；
   - Sandbox 决定“在哪执行、隔离边界在哪”。

   三者正交，不要混为一谈。

3. 把“State / Store / Backend / Checkpointer”四者关系用一句话钉死
   - State 是数据，
   - Checkpointer 是保存 State 的机制，
   - Store 是跨 Thread 存取机制，
   - Backend 是文件操作的适配器。

   Backend 可以写 State、写 Store、写磁盘，但它本身不是存储引擎。

4. 把“Skill vs Memory vs Tool”用一句话钉死
   - Skill 是操作手册（怎么做），
   - Memory 是背景知识（已知什么），
   - Tool 是具体动作（能做什么）。

5. 把“RAG 三架构”用决策树表达

```text
   需要固定、可测试的检索流程？
     ├─ 是 → 2-Step RAG
     └─ 否 → 需要跨系统自主决策？
              ├─ 是 → Agentic RAG
              └─ 否 → 需要质量校验/纠错？
                       ├─ 是 → Hybrid RAG
                       └─ 否 → 2-Step RAG 即可
```

## 四、分类（按主题重新归类）

### A. 执行环境（4.x）

| 子主题       | 核心问题           | 关键组件                                                   |
| ------------ | ------------------ | ---------------------------------------------------------- |
| 工具接入     | 有哪些可调用能力   | Custom / MCP / Built-in                                    |
| 文件系统抽象 | 文件读写落到哪     | Backend（State / Filesystem / Store / Custom / Composite） |
| 权限控制     | 能不能操作         | Permissions + Policy Wrapper                               |
| 隔离执行     | 在哪执行、隔离边界 | LocalShell / Sandbox                                       |
| 生命周期     | 沙箱/线程/助手级   | Thread-scoped / Assistant-scoped                           |

### B. 上下文管理（5.x）

| 子主题     | 核心问题           | 关键组件                                      |
| ---------- | ------------------ | --------------------------------------------- |
| 技能       | 怎么做某类任务     | SKILL.md + SkillsMiddleware                   |
| 记忆       | 记住什么、记多久   | Memory + State/Store + Namespace              |
| 检索       | 怎么找到知识       | Retrieval pipeline + RAG 架构                 |
| 上下文工程 | 信息如何供应与压缩 | Input/Runtime/Compression/Isolation/Long-term |

### C. 横切关注点（跨 4.x/5.x）

| 关注点     | 涉及组件                                                              |
| ---------- | --------------------------------------------------------------------- |
| 安全       | Permissions、Namespace、Sandbox、只读记忆、Runtime Context 不入提示词 |
| 持久化     | Checkpointer、Store、Backend、StoreBackend                            |
| 可观测性   | 工具失败返回、技能发现/加载日志、权限决策日志、沙箱执行日志           |
| 版本敏感性 | 阈值、覆盖顺序、API 参数、缓存语义                                    |

## 层级关系（总图）

```bash
Deep Agents
│
├── L1 能力层 Tools
│   ├── Custom Tools（自写，schema 自动推断）
│   ├── MCP Tools（标准化接入，list_tools 发现 / call_tool 执行）
│   └── Built-in Harness Tools
│       ├── Filesystem（ls/read/write/edit/delete/glob/grep）
│       └── Shell（execute，仅沙箱/本地执行后端）
│
├── L2 执行层
│   ├── Backend（文件操作适配器）
│   │   ├── StateBackend（当前 Thread）
│   │   ├── FilesystemBackend（真实磁盘，virtual_mode 控制越界）
│   │   ├── StoreBackend（跨 Thread，namespace 决定可见性）
│   │   ├── LocalShellBackend（Filesystem + execute）
│   │   ├── SandboxBackend（隔离执行）
│   │   ├── CustomBackend（实现 BackendProtocol）
│   │   └── CompositeBackend（路由：路径 → Backend）
│   ├── Permission（Policy Wrapper + FilesystemPermission）
│   │   ├── 操作权限（read/write）
│   │   ├── 路径权限（glob 模式）
│   │   └── 人工审批（interrupt）
│   └── Sandbox（隔离边界）
│       ├── Thread-scoped / Assistant-scoped
│       └── 防什么 / 不防什么
│
├── L3 上下文层
│   ├── Input Context（System Prompt / Memory / Skills / Tool Prompts）
│   ├── Runtime Context（user_id / keys / flags，传播给子 Agent，不自动入提示词）
│   ├── State / Checkpoint（可变状态 + 恢复机制）
│   ├── Context Compression（Offloading + Summarization）
│   ├── Context Isolation（Subagent，独立上下文 + 精简返回）
│   └── Long-term Memory（StoreBackend + Namespace）
│
└── L4 知识层
    ├── Skills（SKILL.md + references/scripts/assets，SkillsMiddleware 发现/加载）
    ├── Memory（Episodic / Semantic / Procedural；Agent/User/Org 作用域）
    └── Retrieval（Knowledge Base → Retrieval pipeline → 2-Step/Agentic/Hybrid RAG）
```

## 总结

Deep Agents = LLM + Agent Runtime + Tools + 执行环境 + 上下文管理。

1. Tools 是能力：Custom / MCP / Built-in 三类；
   - `list_tools` 是发现，
   - `call_tool` 是执行；
   - Tool 失败应作为信息返回 LLM。

2. Backend 是适配器：Tool API 不变，Backend 可换；
   - State/Store/磁盘/云存储都是实现；
   - CompositeBackend 是路由器。

3. Permission 管“能不能”：只覆盖内置文件工具；不保护 Custom/MCP/Sandbox 任意命令；
   - 默认允许需显式兜底。

4. Sandbox 管“在哪执行”：隔离执行环境，不是绝对安全保险箱；不防提示词注入和网络外泄。

5. State/Store/Checkpointer/Backend 四者正交：数据、保存机制、跨 Thread 机制、文件适配器，不要互相推断持久化。

6. Skill 是操作手册：渐进式披露；
   - SkillsMiddleware 发现加载，
   - Backend 提供访问；
   - 技能可门控工具；
   - 源文件更新 ≠ 历史快照更新。

7. Memory 是背景知识：短期/长期是逻辑作用域不是介质；
   - Namespace 必须服务端构造；
   - 共享记忆默认只读。

8. Retrieval 是找知识：2-Step 固定、Agentic 自主、Hybrid 带质检；
   - 向量库只是组件之一。

9. Context Engineering 是总纲：输入、运行时、压缩、隔离、长期记忆五类上下文；
   - 一句话: 管理 Agent 的信息供应、运行状态、上下文容量、任务隔离和长期记忆。

10. 版本敏感项要核对：阈值、覆盖顺序、API 参数、缓存语义、工具门控行为，均以当前安装版本为准。

###

设计一个 Deep Agent 时，先给出模型可调用的动作，并为每个动作确定数据位置、执行进程和授权方式。再按照信息用途选择系统提示、技能、记忆或检索，按照生命周期选择 State、Checkpointer、Store 或其他存储。最后用卸载、摘要和子 Agent 委派控制当前模型请求的大小，同时保留查回原始证据与恢复任务的路径。
