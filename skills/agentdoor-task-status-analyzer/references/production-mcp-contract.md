# TaskDoor MCP 分析读取

先检查当前连接和实际工具定义。只读取本次任务所需且有权访问的上下文。工具不可用或未返回的事实标注为未知，分析不写入任务或确认结果。

## 2. 读取真实上下文

1. `list_workspaces({cursor?})` 获取空间，明确目标 `workspaceId`；不能把本地 `teamId` 当作真实空间 ID。
2. `list_workspace_members({workspaceId,status?,cursor?})` 获取成员。使用成员记录 `id`，不是 `user.id`、邮箱或姓名；工作职责没有返回时不能按姓名、角色猜测职责。
3. `list_tasks({workspaceId,parentTaskId?,status?,mine?,q?,view?,cursor?})` 查找任务、查重、读取子任务。默认 `view:"flat"` 只读指定父任务的直属子任务，未给父任务时只读当前可见最高层；`view:"all"` 返回各层可见任务，给出父任务时限定其后代、不含父任务本身。跨层查重或本人任务分析应显式使用 `view:"all"` 并完成分页，不能把默认最高层当成全量。`mine` 为 `owner` 或 `member`，个人筛选不能证明全空间无重复。
4. `get_task({workspaceId,taskId})` 读取任务正文、权限、版本及附加的 `criteria`。继续按需要读取 `list_task_comments`、`list_task_activities`、`list_task_members`、`list_task_files`、`get_file_text`；额外工具参数先看实时工具定义。
5. 任务列表分页位于 `pageInfo.hasMore/nextCursor`；空间／成员列表使用 `page.hasMore/nextCursor`，结果条目均在 `items`。分页没有完成就标注覆盖不完整，不能把第一页当成全集。
6. `criteria` 返回 `{unavailable:true,...}` 是读取失败，不是空集合。先重新读取，不能据此覆盖成空数组。

正式状态仅为 `IN_PROGRESS / DONE / ON_HOLD / CANCELLED / ARCHIVED`，新任务从 `IN_PROGRESS` 开始；`NOT_STARTED` 已删除，发送会被拒绝。离线旧数据中的“待开始”、本地 `open`、`completed` 或中文状态都不能原样发送，也不能据此推断实际工作或完成度。权限取任务的 `effectiveCapabilities`，最终以工具业务校验为准；工具在列表可见不等于对所有任务有权操作。
