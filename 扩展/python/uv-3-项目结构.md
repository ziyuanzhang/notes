# uv-3-项目结构

```text
my-ai-project/
│
├── .venv/                  # Python 虚拟环境
│
├── src/
│   └── my_ai_project/
│       ├── __init__.py
│       ├── main.py
│       ├── api/
│       ├── services/
│       ├── models/
│       └── core/
│
├── tests/
│
├── pyproject.toml          # 项目元数据、依赖声明、配置
├── uv.lock                 # 精确依赖锁定文件
├── .python-version
├── README.md
└── .gitignore
```

- 这里有三个最重要的文件或目录：
  1. pyproject.toml: 【项目定义】

     告诉 uv：这是一个什么项目，需要什么依赖，使用什么 Python 版本，以及如何构建项目。

  2. .venv/：【运行环境】

     保存项目实际使用的 Python 解释器、第三方包及其相关文件。

  3. uv.lock：【版本锁定】

     记录依赖解析后的具体版本及相关依赖信息，保证不同机器安装结果一致。

## 层级关系

<img src="./img/uv层级关系.png"  alt='层级关系' width=800/>

特别强调：uv.lock 应该提交到 Git，.venv 不应该提交到 Git。

因为前者是团队共享的依赖版本依据，后者是每个人本机实际生成的运行环境。
