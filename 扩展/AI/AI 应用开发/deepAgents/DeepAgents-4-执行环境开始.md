# DeepAgents-4-执行环境开始

工具是接口、后端是实现、权限是「能不能碰」、沙箱是「在哪碰且隔离」——四者正交，缺一层的隔离都会漏

（尤其：Permissions 管不到 MCP/Custom/Shell 任意命令，Sandbox 默认不断网）。
