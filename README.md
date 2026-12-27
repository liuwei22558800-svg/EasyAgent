# EasyAgent Multi-Agent System

EasyAgent 是计划使用易语言 5.9 开发的本地多智能体协作系统，目标运行环境为 Windows 11 64 位。

项目计划通过 HTTP 与本地 llama.cpp 推理服务通信，并使用 SQLite 保存任务、记忆、日志和经验。多个 Agent 将支持并行执行、沟通、审查与任务协商。第一版仅启用 A 级自主能力，预留 B、C 级扩展接口。

## 项目目录

- `docs/` 存放项目计划、架构、接口和开发规则文档。
- `design/` 存放 AI-01 至 AI-10 的设计材料。
- `src/` 存放易语言源代码。
- `tests/` 存放测试材料。
- `releases/` 存放发布相关材料。

## 当前状态

项目处于初始化阶段，尚未开发业务代码。基础文档待确认后补充。初始化结果见 `docs/PROJECT_INITIALIZATION_REPORT.md`。