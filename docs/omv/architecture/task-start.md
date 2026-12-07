# 从 Agent 配置到任务启动

用户要核对两份交付说明中的日期和负责人。创建 Agent 时，还没有任务、工作目录或模型对话。直到任务启动，OMV 才把模型连接、工作组策略和本次材料结合起来。

## 第一步：登记可复用的 Agent

控制台请求 `POST /api/agents`。Go 后端的 `internal/web/agents.go` 负责规范化配置并保存至注册表 `agents.json`。记录包含名称、执行类型、模型服务地址及模型等信息。查询视图通过 `api_key_configured` 表示密钥是否已配置。一个 Agent 可以被多个工作组引用。

## 第二步：把 Agent 配置为工作单元

`POST /api/worker-groups` 把 Agent 名称与工程结构、允许角色、并发、优先级和超时一起保存在 `groups.json`。这里可以把同一个模型连接用于不同任务分工。例如，黑板工作组让成员承担 reason 或 explore；IOA 工作组使用 Pi 的 participant 槽位。并发描述可用执行资源，一个槽位可以先后执行多项工作。

`internal/web/worker_groups.go` 中的 `Resolve` 读取被引用的 Agent，把模型配置与组内成员策略组装为任务可用的执行池配置。工作组决定工程结构，任务创建请求通过工作组名称选中它。

## 第三步：接收材料，返回任务号

1. 客户端向 `POST /api/tasks` 提交初始材料、验收目标和工作组。以示例而言，材料是两段交付说明，目标是逐项列出原值、差异和出处。
2. `internal/web/server.go` 的 `createTask` 校验工作组和工程模板，分配任务 ID 和任务目录。随请求上传的附件在执行前保存。默认项目目录位于该任务目录下，供此次任务使用。
3. Server 准备工作环境模板，构造 `task.Config`，登记任务状态及事件通道，再交给 `startTaskRun`。服务端在后台运行任务，创建接口以 HTTP 201 返回 `{"id":"…"}`。此时可以订阅任务事件，模型执行结果稍后按同一个 ID 查询。
4. `internal/task/task.go` 的 `Run` 选择对应 Runner，打开任务监控库，准备模板和执行池。池就绪后发出 `task_environment_ready`。要确认第一个工作单元确实开始执行，应继续查看 `run.started`。
