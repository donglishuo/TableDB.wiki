新建 dqlite 分支, 每个阶段两个星期左右
* 验证 dqlite 接口的可行性
  * dqlite 通过 sqlite3_config 接口为 sqlite 添加了 replication 的接口
    * replicationBegin,
    * replicationAbort,
    * replicationFrames,
    * replicationUndo,
    * replicationEnd, 
  * 需要验证在lua层的可行性
  * dqlite 还有计划用 sqlite VFS 实现复制的分支
* 适配 lua 接口
  * 这块主要基于 CanonicalLtd go-sqlite 实现的 (c)go 代码 和 lua c binding 本身的机制实现在 lua 层面的replication 接口
    * ReplicationLeader
    * ReplicationFollower
    * ReplicationFrames
    * ...
* 将 npl raft port 过去
  * 适配 npl raft 到 lua 的 replication 的接口
  * hashicorp raft implementation
  * leader notification
  * simplify FSM interface
* 完善 npl raft 现有实现
  * snapshot/apply 等异步化

----

* tabledb client （nplc package）
* 配置文件集中到单一文件 方便修改和维护
* 解决server端必须和client端在同一子网的问题
* 提高数据库的稳定性
* 提供备份、迁移、恢复功能
* 提供便捷有效的图形化数据操作的解决方案，如MySQL的workbanch等