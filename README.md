# AsyncFlow Agent Router

High-concurrency async task & stateful multi-agent / multi-device router in Go, evolved from the `FlowServer` + `Worker` async scheduling architecture.

## Why This Exists

Traditional container/URL load balancing assumes stateless, short-lived HTTP requests. Multi-agent and multi-device workloads break that assumption:

- **Stateful execution**: Agents hold KV cache, sandbox filesystem state, or active device sessions. Blind round-robin destroys cache locality and session affinity.
- **Dynamic task trees**: Agents spawn sub-tasks, retries, and tool calls dynamically, requiring causal lineage tracking and cascading cancellation.
- **Dormancy & wake-up**: Idle sandboxes suspend to snapshots; incoming callbacks or follow-up turns must be parked briefly while the target runtime resumes.

## Core Architecture

1. **4-Segment Self-Routing Task ID**: `<pool_hint>_<uuidv7>_<lineage_hash>_<epoch>`
   - `pool_hint`: O(1) shard/pool/device affinity routing without an extra index lookup.
   - `uuidv7`: Time-ordered 48-bit timestamp prefix to eliminate B+Tree page splits under high-concurrency writes.
   - `lineage_hash`: Links `root_task_id` and `parent_task_id` for cascading cancellation and step replay.
   - `epoch`: Monotonic fencing token to reject stale writes from resurrected or timed-out workers.
2. **FlowServer Control Plane**: Priority queue (`order_time`), dual-layer state machine (`status` + `task_stage`), progressive retry backoff, and Redis fencing locks.
3. **Stateful Sandbox / Device Pool Router**: Warm pool management, request parking during sub-second snapshot restore, and capacity-aware endpoint picking.

## Roadmap (Tracked in Issues)

- `#1`: Self-routing 4-segment Task ID package (`pkg/taskid`)
- `#2`: FlowServer control plane & Worker/Agent pool priority scheduler
- `#3`: Stateful sandbox/device pool warm-up, request parking & affinity routing
- `#4`: Multi-agent causal tree cancellation, step replay & eval adapter

<details>
<summary>中文说明</summary>

### 项目定位

基于 Go 实现的高并发异步任务调度与有状态多 Agent / 多设备路由控制面，由传统 `FlowServer` + `Worker` 异步任务流架构演进而来。

### 解决的核心痛点

传统容器与 URL 负载均衡假设后端无状态且请求短平快，而多 Agent 与多设备场景彻底打破了这一前提：

- **有状态执行**：Agent 持有 KV Cache、沙箱文件系统或真机连接会话，盲目轮询会破坏缓存命中与会话亲和性。
- **动态任务树**：Agent 会动态派生子任务、工具调用与重试分支，需要因果链路追踪与级联取消能力。
- **休眠与唤醒**：闲置沙箱挂起为快照后，新到达的回调或续聊请求需要先暂存挂起（Request Parking），待运行时唤醒后再精准投递。

### 核心架构

1. **四段式自路由任务 ID**：`<pool_hint>_<uuidv7>_<lineage_hash>_<epoch>`
   - `pool_hint`：O(1) 定位目标池、分片或设备亲和节点，免去额外全局索引查询。
   - `uuidv7`：时间有序前缀，消除高并发写入 MySQL 时的 B+ 树页分裂。
   - `lineage_hash`：关联 `root_task_id` 与 `parent_task_id`，支持整棵任务树级联取消与单步重放。
   - `epoch`：单调递增的 Fencing Token，物理拦截超时复活节点产生的脑裂脏写。
2. **FlowServer 控制面**：基于 `order_time` 的相对优先级调度、`status` + `task_stage` 双层状态机、渐进式退避重试与 Redis 分布式锁。
3. **有状态沙箱 / 设备池路由**：预热池管理、休眠唤醒期间的请求挂起，以及基于队列深度与缓存亲和度的智能选点。

### 演进路线（见 Issues）

- `#1`：四段式自路由 Task ID 核心包（`pkg/taskid`）
- `#2`：FlowServer 控制面与高并发优先级调度器
- `#3`：有状态沙箱/设备池预热、请求挂起与亲和路由
- `#4`：多 Agent 因果树级联取消、步骤重放与评测适配层

</details>
