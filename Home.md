Welcome to the deanzhou.github.io wiki!
| 日期 | 作者 | 补充REDIS集群项目 |
| ---  | --- | --- |
| 20151210 | 周国忠 | 关于迁移槽位问题 |
> 对redis集群槽位迁移机制的研究。适合DBA及开发人员查阅。

### 1.背景介绍
20151208下午对个人中心的redis集群进行扩容时遇到故障。(http://dba.kgidc.cn/%E6%9E%B6%E6%9E%84%E6%96%B9%E6%A1%88/%E4%B8%AA%E4%BA%BA%E4%B8%AD%E5%BF%83-redis3.0%E9%83%A8%E7%BD%B2)</br>

* 10.1.3.48的主机IO上升，达到100%
* 10.1.3.48的主机内存上升，超过了设置的最大内存20G

KMC监控如下：

12月8日 14点20分开始做分片迁移，内存开始急剧上升
<img src="http://10.16.4.30:8088/deanzhou/redis_breakdown/redis_memory.png" alt="BBS" title="BBS" width="800">

当时的IO情况也是逐渐恶化
<img src="http://10.16.4.30:8088/deanzhou/redis_breakdown/redis_io.png" alt="BBS" title="BBS" width="800">

### 2. 问题分析
* 针对当时内存急剧上升，可以定位为迁移过程导致，而并非业务写入引起，迁移中会将源节点的槽位和对应的key值迁出，并同时DEL迁移出的KEY，具体可以参看：[Redis集群迁移原理](http://www.redis.io/commands/cluster-setslot)</br>
* 针对当时IO急剧恶化，通过查看当时的日志，发现当时有大量的AOF日志重写，重写落地时导致IO上升。

附：Redis集群迁移原理
> CLUSTER SETSLOT slot IMPORTING|MIGRATING|STABLE|NODE [node-id]

>Available since 3.0.0.
Time complexity: O(1)
CLUSTER SETSLOT is responsible of changing the state of an hash slot in the receiving node in different ways. It can, depending on the subcommand used:
MIGRATING subcommand: Set a hash slot in migrating state.
IMPORTING subcommand: Set a hash slot in importing state.
STABLE subcommand: Clear any importing / migrating state from hash slot.
NODE subcommand: Bind the hash slot to a different node.
The command with its set of subcommands is useful in order to start and end cluster live resharding operations, which are accomplished by setting an hash slot in migrating state in the source node, and importing state in the destination node.
Each subcommand is documented below. At the end you'll find a description of how live resharding is performed using this command and other related commands.
CLUSTER SETSLOT <slot> MIGRATING <destination-node-id>
This subcommand sets a slot to migrating state. In order to set a slot in this state, the node receiving the command must be the hash slot owner, otherwise an error is returned.
When a slot is set in migrating state, the node changes behavior in the following way:
If a command is received about an existing key, the command is processed as usually.
If a command is received about a key that does not exists, an ASK redirection is emitted by the node, asking the client to retry only that specific query into destination-node. In this case the client should not update its hash slot to node mapping.
If the command contains multiple keys, in case none exist, the behavior is the same as point 2, if all exist, it is the same as point 1, however if only a partial number of keys exist, the command emits a TRYAGAIN error in order for the keys interested to finish being migrated to the target node, so that the multi keys command can be executed.
CLUSTER SETSLOT <slot> IMPORTING <source-node-id>
This subcommand is the reverse of MIGRATING, and prepares the destination node to import keys from the specified source node. The command only works if the node is not already owner of the specified hash slot.
When a slot is set in importing state, the node changes behavior in the following way:
Commands about this hash slot are refused and a MOVED redirection is generated as usually, but in the case the command follows an ASKING command, in this case the command is executed.
In this way when a node in migrating state generates an ASK redirection, the client contacts the target node, sends ASKING, and immediately after sends the command. This way commands about non-existing keys in the old node or keys already migrated to the target node are executed in the target node, so that:
New keys are always created in the target node. During an hash slot migration we'll have to move only old keys, not new ones.
Commands about keys already migrated are correctly processed in the context of the node which is the target of the migration, the new hash slot owner, in order to guarantee consistency.
Without ASKING the behavior is the same as usually. This guarantees that clients with a broken hash slots mapping will not write for error in the target node, creating a new version of a key that has yet to be migrated.
CLUSTER SETSLOT <slot> STABLE
This subcommand just clears migrating / importing state from the slot. It is mainly used to fix a cluster stuck in a wrong state by redis-trib fix. Normally the two states are cleared automatically at the end of the migration using the SETSLOT ... NODE ... subcommand as explained in the next section.
CLUSTER SETSLOT <slot> NODE <node-id>
The NODE subcommand is the one with the most complex semantics. It associates the hash slot with the specified node, however the command works only in specific situations and has different side effects depending on the slot state. The following is the set of pre-conditions and side effects of the command:
If the current hash slot owner is the node receiving the command, but for effect of the command the slot would be assigned to a different node, the command will return an error if there are still keys for that hash slot in the node receiving the command.
If the slot is in migrating state, the state gets cleared when the slot is assigned to another node.
If the slot was in importing state in the node receiving the command, and the command assigns the slot to this node (which happens in the target node at the end of the resharding of an hash slot from one node to another), the command has the following side effects: A) the importing state is cleared. B) If the node config epoch is not already the greatest of the cluster, it generates a new one and assigns the new config epoch to itself. This way its new hash slot ownership will win over any past configuration created by previous failovers or slot migrations.
It is important to note that step 3 is the only time when a Redis Cluster node will create a new config epoch without agreement from other nodes. This only happens when a manual configuration is operated. However it is impossible that this creates a non-transient setup where two nodes have the same config epoch, since Redis Cluster uses a config epoch collision resolution algorithm.
Return value
Simple string reply: All the subcommands return OK if the command was successful. Otherwise an error is returned.
Redis Cluster live resharding explained
The CLUSTER SETSLOT command is an important piece used by Redis Cluster in order to migrate all the keys contained in one hash slot from one node to another. This is how the migration is orchestrated, with the help of other commands as well. We'll call the node that has the current ownership of the hash slot the source node, and the node where we want to migrate the destination node.
Set the destination node slot to importing state using CLUSTER SETSLOT <slot> IMPORTING <source-node-id>.
Set the source node slot to migrating state using CLUSTER SETSLOT <slot> MIGRATING <destination-node-id>.
Get keys from the source node with CLUSTER GETKEYSINSLOT command and move them into the destination node using the MIGRATE command.
Use CLUSTER SETSLOT <slot> NODE <destination-node-id> in the source or destination.
Notes:
The order of step 1 and 2 is important. We want the destination node to be ready to accept ASK redirections when the source node is configured to redirect.
Step 4 does not technically need to use SETSLOT in the nodes not involved in the resharding, since the configuration will eventually propagate itself, however it is a good idea to do so in order to stop nodes from pointing to the wrong node for the hash slot moved as soon as possible, resulting in less redirections to find the right node.

### 3.问题解决建议
* 建议在做迁移前检查集群整体环境，包括集群是否正常，CPU、IO及内存负载情况，最好在做迁移分片前，对节点手动进行一次AOF重写操作(BGREWRITEAOF),防止在迁移时发生AOF重写。

* 当前AOF的保存模式的参数设置的是appendfsync everysec，可以根据具体需求的情况降级该参数为no,那么只有在redis正常关闭时才会触发AOF落地。

