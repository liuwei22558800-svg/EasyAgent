# EasyAgent 总体架构

## 设计状态

本文为第一版设计草案。模块名称表示逻辑边界，尚未实现。目标为 Windows 11 64 位，业务逻辑使用易语言 5.9。技术适配方式需按 INTERFACE_SPEC.md 验证。

## 系统分层

用户提交任务后，AgentCore 组织任务生命周期。Planner 生成步骤，AgentManager 管理执行单元，MultiAgent 组织多个执行单元的协作。模型请求经 LLMClient 进入单一的本地 llama.cpp 服务。数据经各数据管理模块访问 SQLite，事件进入日志系统。

依赖按以下方向组织

1. AgentCore 调用规划、调度、自主决策和协作模块。
2. 协作模块使用消息、共享记录和评审结果，不直接修改其他模块内部状态。
3. 执行单元经 ToolManager 发起工具请求，PermissionManager 和 SecurityManager 分别提供授权决定与规则约束。
4. 模型适配与数据管理位于下层。数据管理模块依赖 SQLite 适配层，日志系统接收结构化事件。

下层通过返回值或事件记录报告结果，由上层处理。事件发布方不依赖订阅方实现，避免循环引用。初版可在单进程中按逻辑模块划分，进程与线程方案待验证。

## 模块职责与依赖

| 模块 | 职责 | 主要依赖 |
| --- | --- | --- |
| AgentCore | 控制任务生命周期、步数与结束条件，汇总结果 | Planner、AgentManager、MultiAgent、AutonomyManager、EventMonitor |
| LLMClient | 封装本地模型请求、响应和超时结果 | HTTP 与 JSON 适配，具体实现待验证 |
| Planner | 将目标拆为可检查的步骤，提出计划修订 | LLMClient |
| AgentManager | 管理 Agent 身份、运行状态和调度队列 | LLMClient、ToolManager |
| MultiAgent | 协调多个 Agent 的任务分配与执行顺序 | AgentManager、AgentCommunication、TaskNegotiator、ConflictResolver、PeerReview |
| AgentCommunication | 传递带任务关联的消息并记录收发状态 | SQLite 适配层 |
| SharedWorkspace | 保存共享任务产物及版本，报告更新冲突 | SQLite 适配层 |
| PeerReview | 对产物提出复核意见和结论 | LLMClient、SharedWorkspace |
| TaskNegotiator | 形成任务调整建议，记录协商结果 | AgentCommunication |
| ConflictResolver | 汇总冲突并提出处理建议，必要时升级 | 协商与复核结果 |
| EventMonitor | 汇集事件，报告进度、超时与取消状态 | 日志系统 |
| AutonomyManager | 根据自主等级决定可提出或执行的协作调整 | 独立的权限决定结果 |
| ToolManager | 管理工具登记、白名单与受控调用结果 | PermissionManager、SecurityManager |
| SecurityManager | 管理由系统负责人定义的核心规则及规则符合性判断 | 规则定义 |
| PermissionManager | 根据任务授权范围与批准状态给出权限决定 | 权限记录、SecurityManager |
| MemoryManager | 保存和检索任务记忆与长期记忆 | SQLite 适配层 |
| KnowledgeManager | 管理带来源的知识条目 | SQLite 适配层 |
| ExperienceManager | 保存任务结果、经验及来源 | SQLite 适配层 |
| LearningManager | 从经验形成改进建议，提交人工或主 Agent 审核 | ExperienceManager、Evaluator |
| Evaluator | 按任务验收条件评估结果 | 任务结果、复核记录 |
| SQLite | 提供持久化与事务边界 | SQLite 运行时，待验证 |
| 日志系统 | 记录任务事件和审计结果，支持按任务追踪 | SQLite 适配层 |

表中依赖为逻辑调用方向。AgentCore 负责把独立模块返回的结果交给后续模块。SharedWorkspace 的产物版本由调用方携带，版本不一致时返回冲突，交由上层处理。各数据管理模块直接使用持久化适配层，避免互相调用。

## 执行流程

1. AgentCore 创建任务，记录预算和取消状态，调用 Planner。
2. 主 Agent 确认计划，AgentManager 安排执行，MultiAgent 协调消息与共享产物。
3. 工具请求经 ToolManager 获取权限决定；未获批准的危险操作等待授权或终止。
4. PeerReview 提交复核意见。TaskNegotiator 和 ConflictResolver 形成调整建议，交主 Agent 决定重大变更。
5. Evaluator 评估结果，MemoryManager 和 ExperienceManager 保存有来源的记录。EventMonitor 汇总状态并记录日志。

## 自主能力与权限

- A 级有限自主。能主动观察、质疑、复核和提出建议，重大调整由主 Agent 批准。
- B 级高度自主。能在授权范围内自主协商、交换任务和建立临时协作关系。
- C 级完全自主协作。能在既定规则内自主组队、协商、重分工、审查和纠错。

第一版仅启用 A 级。AutonomyManager 为 B、C 保留扩展位置，未实现的等级不得启用。自主等级不能等同于安全权限等级。Agent 不得修改核心规则，所有危险操作必须经过权限控制。审计日志、超时、最大步数、取消和资源限制属于第一版验收范围。

## 数据与运行边界

任务、消息、产物版本、记忆、经验和审计事件以任务标识关联。计划采用短事务记录状态变化，具体 SQLite 访问方式与并发行为待验证。模型服务异常时保留任务状态并报告失败；恢复策略需通过中断测试确认。学习仅产生建议，不自动修改核心规则或模块接口。
