# Planner-Worker：把计划和产出连成图

Planner-Worker 把“计划做什么”本身保存为图节点。初始图有 origin 和 goal。Planner 是创建 Intent 的角色；Worker 每次处理一个已分配的 Intent，产生 Fact 或 Finding。这使读者可以直接从某项工作沿图追到它的产出。

## 沿一次交付读图

Planner 读到原始材料、目标和已有图后，建立“核对交付日期”的 Intent。Worker 取得这项工作，确认材料 A 写 15 日、材料 B 写 18 日，提交有证据的结果。图中保留原 Intent，使用产出关系连接新 Fact，同时更新 Intent 的状态。如果还需要核对负责人，Planner 可以继续建立另一项工作。Todo 作为独立清单保存，供跟踪未完成事项。

Planner 与 Worker 都从当前快照渲染图视图。Planner 还接收图版本和工作目录索引；Worker 的上下文标明当前 Intent 和步骤 ID。看到同一张图的两个角色，拥有不同的写入职责。

## 任务凭什么完成

Planner 提交完成判断时，需要引用已确认的真实 Fact。仅有初始目标或已有计划，无法满足该校验。例如，“已创建日期核对 Intent”只能说明工作已安排；“两份原文分别为 15 日和 18 日”的已确认 Fact 才能支撑日期结论。

## 与黑板对照

黑板以 Fact 和推进事实的 Intent 边来读推理路径；本结构可以直接查 Intent 节点，再找它产出的节点。持久化也分别实现：本结构使用任务内的 `artex.db`，对外结构名为 `planner-worker`。结果页从这张图读取 Fact、Finding 和 Todo 统计。

源码中的 Runner 与上下文装配在 `internal/solution/artex/artex.go`，提交和证据校验在 `outcomes.go`，图存储在 `exploration.go`。
