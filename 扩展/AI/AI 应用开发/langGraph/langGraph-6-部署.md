# langGraph-6-部署

- 区分

  | 名称                            | 本质                                 |
  | ------------------------------- | ------------------------------------ |
  | LangGraph                       | 构建和执行 Agent 工作流的框架        |
  | LangGraph Server / Agent Server | 将 Agent 包装成可通过 API 调用的服务 |
  | LangSmith Cloud                 | 托管 Agent Server 的云平台           |
  | LangSmith Studio                | 可视化查看、调试 Agent 的界面        |
  | LangGraph SDK                   | 客户端，负责调用 Agent Server        |

- Observability 可观测性
  trace: 追踪、 run: 运行记录、 Evaluation: 评估、 Monitoring: 监控、

  | 概念       | 含义                 | 类比                   |
  | ---------- | -------------------- | ---------------------- |
  | Trace      | 一次完整执行链路     | 一次 HTTP 请求的全链路 |
  | Run        | 链路中的一个执行单元 | 一个函数或子调用       |
  | Parent Run | 父级执行记录         | 调用者                 |
  | Child Run  | 子级执行记录         | 被调用的函数           |

- Replay：回放、Audit：审计
