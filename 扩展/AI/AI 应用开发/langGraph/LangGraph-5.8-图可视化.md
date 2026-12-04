# LangGraph-5.8-图可视化

如何把已经编译完成的 LangGraph 工作流，转换成可阅读的流程图，用于检查拓扑结构、理解控制流和排查路由问题。

它属于 Graph API 的开发辅助能力，而不是 Graph 的运行机制。

重要定位：
draw_mermaid()、draw_mermaid_png() 和 draw_png() 不负责执行 Graph，也不负责调度节点。它们只是读取 Graph 的结构描述，然后将其转换为可视化结果。

## 一、概念理解

| 概念             | 含义             |
| ---------------- | ---------------- |
| Graph Definition | Graph 的定义     |
| Graph Execution  | Graph 的实际执行 |

get_graph() 读取的是 Graph 的结构信息，而不是某次执行的完整过程。

Graph Visualization = 静态结构可视化，不等于运行时执行轨迹可视化。

## 二、为什么需要？

主要有三个用途：

1. 开发检查：检查 Graph 的拓扑结构是否符合设计。
2. 调试路由：检查条件边、循环和节点连接是否正确。
3. 文档维护：把 Graph 图放进 README、技术设计文档或 PR 中。

## 三、层级关系

```text
LangGraph
│
├── Graph API：定义和构建工作流
│   ├── StateGraph
│   ├── Nodes
│   ├── Edges
│   ├── Conditional Edges
│   └── Subgraphs
│
├── Graph Compilation：编译工作流
│   └── compile()
│
├── Graph Visualization：可视化工作流
│   ├── get_graph()
│   ├── draw_mermaid()
│   ├── draw_mermaid_png()
│   └── draw_png()
│
└── Graph Execution：执行工作流
    ├── invoke()
    ├── ainvoke()
    ├── stream()
    └── astream()
```

一个容易混淆的地方: `.add_conditional_edges("node1", router)` 这里的 router 不是一个 Graph Node。
它是条件路由函数，负责根据当前 State 决定下一步走哪条边。不会额外产生一个叫 router 的节点。

## 四、工作原理

get_graph() 负责取得可绘制的 Graph 表示，后面的 draw_xxx() 负责转换为指定格式。

1. 获取 Graph 结构: 它返回可绘制的 Graph 表示对象。

   注意它不是原来的 StateGraph 构建器，也不是执行中的 State。

2. 输出格式
   - draw_mermaid(): Mermaid 文本
   - draw_mermaid_png() :PNG 图片

## 五、 绘图方式

1. Mermaid：默认方案

   如果 Graph 结构包含企业内部节点名称、业务流程等信息，就需要考虑把 Mermaid 文本发送给外部服务的隐私风险。

2. Mermaid + Pyppeteer：本地渲染

   它将渲染方式切换到 Pyppeteer。Pyppeteer 是 Python 对 Chromium 浏览器自动化能力的封装。

3. Graphviz：另一种绘图引擎

   这里不再使用 Mermaid，而是使用 Graphviz。

   需要安装：还需要安装系统级 Graphviz 二进制程序。

- 两者的区别：
  - draw_mermaid_png()：基于 Mermaid 语法渲染 PNG。
  - draw_png()：基于 Graphviz 绘图能力生成 PNG。
