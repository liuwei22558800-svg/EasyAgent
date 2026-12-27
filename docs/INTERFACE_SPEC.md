# EasyAgent 接口规范

## 状态与适用范围

本文为第一版设计草案，接口尚未冻结。字段名和状态名是逻辑约定，尚未映射为易语言子程序或支持库命令。所有具体调用签名、第三方库和序列化实现均需验证。

## 通信约定

模块通过明确的请求和结果对象交换数据。调用方提供任务标识、请求标识和截止时间，接收方返回结果或结构化错误。事件携带事件标识、任务标识、发生时间及事件类型。模块不得直接写入其他模块的内部状态。

跨 HTTP 边界计划使用 UTF-8 JSON。时间采用带时区的 ISO 8601 文本，标识使用不透明字符串，布尔值使用 JSON 布尔值。可选字段缺失与空字符串含义不同。必填字段缺失或类型不符时返回错误。HTTP 路径、模型请求格式和响应格式以选定 llama.cpp 版本验证结果为准。

## 统一数据结构

所有对象使用 schema_version 标记结构版本。请求携带 request_id、task_id 和 deadline_at。结果包含 request_id、ok、data 或 error。错误包含 code、message、retryable 和可选的关联标识。业务字段在各对象中单独定义。

| 对象 | 必需字段与含义 |
| --- | --- |
| 任务 Task | task_id、goal、status、owner_agent_id、step_count、max_steps、deadline_at、autonomy_level |
| Agent | agent_id、role、status、task_id、autonomy_level |
| 消息 Message | message_id、task_id、sender_id、recipient_id、kind、body、created_at |
| 工具调用 ToolCall | call_id、task_id、agent_id、tool_name、arguments、permission_id |
| 权限 Permission | permission_id、task_id、agent_id、scope、decision、approved_by、expires_at |
| 记忆 Memory | memory_id、task_id、content、source_id、created_at、kind |

上述字段为逻辑必需项。尚未分配的 owner_agent_id、空闲 Agent 的 task_id、尚未批准时的 approved_by 可为 null。权限对象用于表达授权决定，不代表自主等级。权限缺失、过期或拒绝时不执行相关操作。

任务状态拟为 pending、running、waiting、completed、failed、cancelled。终态不再自动回到运行态。Agent 状态拟为 idle、busy、waiting、stopped。权限决定拟为 pending、allowed、denied。各状态转换由所属模块负责，异常转换返回错误。

## 易语言实现验证

官方帮助描述了用户自定义数据类型、文本型、字节集型及数组等概念。此信息仅支持概念选型，不能替代易语言 5.9 本机编译验证。

| 项目 | 验证状态与验收方式 |
| --- | --- |
| 类型映射 | 待验证。用 5.9 检查文本型、字节集型、整数型、逻辑型及用户自定义数据类型的实际行为，记录边界值 |
| 结构与数组 | 待验证。验证嵌套结构、数组、空值及复制行为；JSON null 的内部表示单独约定 |
| JSON | 待验证。确认可用支持库名称、版本和授权条件，验证中文、转义、数组、null 与往返转换 |
| HTTP | 待验证。确认本地请求、编码、超时与取消能力，记录实际可用接口 |
| SQLite | 待验证。确认运行库位数、访问方式、事务和并发行为 |
| 并发 | 待验证。确认线程或进程方案、对象生命周期、取消与退出行为 |

验证记录应包含环境、库版本、样例输入输出和结果。未验证前不得在接口中承诺具体库函数或线程安全能力。

## 错误码

错误码采用稳定的字符串标识。message 面向诊断，调用方按 code 处理。

| code | 含义 |
| --- | --- |
| INVALID_ARGUMENT | 字段缺失或类型不符 |
| NOT_FOUND | 对象不存在 |
| STATE_CONFLICT | 状态或产物版本冲突 |
| PERMISSION_DENIED | 权限未授予或已过期 |
| TIMEOUT | 截止时间已到 |
| CANCELLED | 任务已取消 |
| LIMIT_EXCEEDED | 步数或资源预算超限 |
| MODEL_UNAVAILABLE | 模型服务不可用 |
| STORAGE_ERROR | 持久化失败 |
| INTERNAL_ERROR | 未分类内部错误 |

## 并发与超时

AgentManager 管理有限队列和并发额度。多个 Agent 共用一个模型服务，LLMClient 的并发上限按实测配置。对同一任务的状态更新按版本检查，冲突返回 STATE_CONFLICT。SQLite 写入采用短事务，实际串行化方式待验证。

每个任务设截止时间、最大步数和资源预算。每次调用的超时不得超过任务剩余时间。取消后停止安排新步骤，已发出的请求能否中断取决于适配能力，待验证。超时与取消记录事件，未确认结束的操作不得标为成功。

## 版本管理

结构版本采用主版本与次版本。破坏性变更提升主版本，兼容性新增可选字段提升次版本。调用方拒绝不支持的主版本。冻结前通过评审记录变更，冻结后须由模块负责人和受影响方共同确认并完成回归。

## 参考资料

- 易语言官方语言帮助 https://www.eyuyan.com/help/zlsc/lang.htm
- 易语言官方常见问题 https://eyuyan.com/first/faq.htm

官方帮助说明自定义数据类型和支持库配置的基础概念。本文未在本机易语言 5.9 编译环境验证上述能力。
