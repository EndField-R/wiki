# Blackboard：从事实推导下一项工作

黑板把推理过程组织为有向无环图。Fact 表示已经记录的事实，Intent 表示以已有事实为依据、要继续完成的一项工作。在原生数据模型里 Fact 是节点，Intent 是边。任务的初始描述与目标给出推理起点及验收方向。

## 一轮怎样推进

1. **Reason 看当前黑板。** Runner 把图的语义视图、图版本、工作目录索引及人工提示交给 Reason。一个任务同时最多运行一个 Reason，以便统一决定接下来要推进的工作。
2. **Explore 执行具体 Intent。** Reason 可以生成“核对两份材料的日期”和“核对负责人”两项 Intent。Runner 按工作组的空闲槽位派发。Explore 收到图视图，以及明确标出的当前 Intent、描述和步骤 ID。
3. **结果回到事实图。** 两个 Explore 可以分别交付“日期相差三天”和“负责人一致”，并附工作区产物。提交结果会改变图状态，Runner 发布相应图事件。新增事实或提示为后续 Reason 提供新的决策依据。

## 并发期间怎样避免旧判断覆盖新事实

Reason 开始时看到的是特定版本的黑板。若它提交时图版本已经冲突，Runner 把这次推理标记为过期，保留相关提示，让下一次判断基于更新后的图。Reason 暂无新 Intent 时，只要已有 Explore 仍在工作，就可以等待它们交付；待办清空后再判断是否汇总并完成。

## 从哪里核对

任务目录的 `bb.db` 保存黑板数据。结果接口从中提取已验证 Fact；工作回合及工作区索引另见 `workers.db`。因此查看一项差异时，可以先看事实，再定位产出它的工作单元。

代码入口为 `internal/solution/blackboard/blackboard.go` 的 `Runner.Run`、`renderReasonPrompt` 和 `renderExplorePromptForPhase`。图的存储、提交与恢复在同目录的 `blackboarddb/`。
