# DeepAgents-4.3-执行环境-后台权限

Permission = 能不能操作；
Backend = 怎么操作 / 存在哪里；

```bash
                         Agent Runtime
                              │
                              ▼
                             LLM
                              │
                              ▼
                       Filesystem Tool
                              │
                              ▼
                        Policy Wrapper
                        （策略包装层）
                              │
                              ▼
                         Permission
                         （权限控制）
                              │
                              ▼
                      FilesystemPermission
                       （文件权限规则）
                              │
                       ┌──────┴──────┐
                       ▼             ▼
                     允许           拒绝
                       │             │
                       ▼             ▼
                    Backend      返回拒绝结果
                       │
                       ▼
                    文件写入
```

## 一、Permissions 解决三个问题 & 管哪些工具

1. 操作权限： 可读，不可写；或者读写都不允许。
2. 路径权限： 可以操作 `/workspace/`，但不能操作 `/secrets/`。
3. 人工审批： 某些写操作先暂停，等人批准。

| 操作类型 | 涵盖的内置工具                | 典型用途             |
| -------- | ----------------------------- | -------------------- |
| read     | ls、read_file、glob、grep     | 浏览、搜索、读取文件 |
| write    | write_file、edit_file、delete | 创建、修改、删除文件 |

**匹配顺序**：第一个匹配的规则决定结果；没有任何规则匹配则默认允许。先查例外 → 再查一般规则 → 最后兜底。

## 二、三条边界

1. delete 删除目录时更严格：删除目录会检查**目标目录及其所有后代**的 write 权限，只要有一个后代被禁，整目录删除即被拒绝（不会「只删允许删的部分」）。

2. CompositeBackend + Sandbox 限制：若默认后端是 Sandbox，权限规则必须限定在**已知路由前缀**内。

3. 父/子 Agent 权限：子 Agent 默认继承父 Agent 权限；**但一旦在子 Agent 定义里单独设 permissions，是完全替换而非追加**。

## 为什么配置了 Permissions仍然可能不安全？

Permissions 只作用于**内置文件工具**（ls/read_file/glob/grep/write_file/edit_file/delete）。
它**不保护**自定义工具、MCP 工具，也**不适用于能任意执行命令的 Sandbox 后端**。

## demo

```python
from deepagents import FilesystemPermission, create_deep_agent

permissions = [
    # 禁止读取或修改敏感文件
    FilesystemPermission(
        operations=["read", "write"],
        paths=["/workspace/.env"],
        mode="deny",
    ),

    # 允许工作区内其他文件
    FilesystemPermission(
        operations=["read", "write"], # 限制什么操作;["read"]、["write"] 或二者同时指定。
        paths=["/workspace/**"], # 限制哪些路径; 使用 Glob 模式，例：/workspace/**、/workspace/.env。
        mode="allow", # 匹配后如何处理; allow 允许、deny 拒绝、interrupt 暂停并请求人工审批。
    ),

    # 拒绝其他路径
    FilesystemPermission(
        operations=["read", "write"],
        paths=["/**"],
        mode="deny", # 兜底
    ),
]

agent = create_deep_agent(
    model=model,
    backend=backend,
    permissions=permissions,
)
```

> （安全红线）：默认允许意味着「只配 allow、不配兜底 deny」时未匹配路径会被放行。**生产环境务必显式加兜底 deny**。
