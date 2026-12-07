# 任务结束与结果回传

## 从一个回合到任务终态

工作单元的一次回合结束，只表示本次派发返回。工程结构还需要决定是否继续派发、等待其他参与者，或提交完成结论。Runner 返回后，`internal/web/server.go` 的 `startTaskRun` 记录状态和结束原因，发布任务级事件并持久化。启用自动报告时，再异步安排报告生成；报告有自己的状态，失败后可以单独重试。

任务时限从执行阶段开始累计，暂停和停机的处理见 `internal/web/task_execution.go`。按计划运行满时限可得到 `done` 和 `runtime_limit`。业务方仍应读取结果，判断实际材料是否足以满足验收目标。

## 客户端何时读取什么

| 用户的问题        | 接口                                                                        | 数据含义                                             |
| ------------ | ------------------------------------------------------------------------- | ------------------------------------------------ |
| 我提交的任务结束了吗？  | GET /api/tasks/{id}，以及该任务的 /events 事件流                                    | 任务状态与生命周期。创建接口返回的 ID 可贯穿后续请求。                    |
| 谁在执行，图有什么变化？ | /api/tasks/{id}/workers、/workers/events 和 /graph、/graph/events（均在同一任务路径下） | 工作单元回合、工具事件与图变更是不同的记录，同一任务中可以交叉查看。               |
| 最终结论和依据是什么？  | GET /api/tasks/{id}/results                                               | 汇总任务、findings、outputs、运行统计及报告状态。不同工程结构提供不同形式的依据。 |
| 如何打开原文件？     | GET /api/tasks/{id}/artifacts，再读 /api/tasks/{id}/artifacts/file           | 先按工作区列出文件，再按路径分块读取。大文件可以按 offset 继续读取。           |
| 如何取得最终报告？    | GET /api/tasks/{id}/report，报告完成后 GET /api/tasks/{id}/report/file          | 终态任务可先查看结构化成果，再按需读取 Markdown 报告。                 |

## 三种工程结构怎样汇入同一个结果页

`internal/web/results.go` 的 `collectResultsFindings` 按工程结构读数据。Blackboard 选取已验证 Fact；Planner-Worker 提取图中的 Fact 和 Finding，同时统计 Todo；IOA 在控制状态完成后，读取关轮理由、协调者和证据消息 ID。工作交付 `outputs` 优先采用报告中整理的交付项，缺少这些项目时从执行记录和工作区结果提取。

在一次真实模型文档核对中，任务完成了 7 个工作回合，Explore 留下 3 条 Checkpoint。结果接口返回“材料 B 晚 3 天、负责人一致”；产物读取接口也能分块返回核对文档。业务系统可以用结构化结论展示列表，用证据引用和文件支持复核。
