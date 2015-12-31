| 日期 | 作者 | 补充REDIS集群项目 | 类型 |
| ---  | --- | --- | --- | --- |
| 20151210 | 周国忠 | 关于迁移槽位问题 | Plus_1 |
| 20151211 | 周国忠 | 关于repl-backlog-size参数 | Plus_2 |
| 20151216 | 周国忠 | 淘汰机制对主从节点影响  | Plus_3 |
| 20151218 | 周国忠 | 关于client-output-buffer-limit参数 | Plus_4 | 
| 20151219 | 周国忠 | 内存优化方案  | Plus_5 |

> 对redis集群槽位迁移机制的研究。适合DBA及开发人员查阅。

## Plus_1

### 1.背景介绍
20151208下午redis集群进行扩容时遇到故障。
* 10.1.3.48的主机IO上升，达到100%
* 10.1.3.48的6379主节点内存上升，超过了设置的最大内存20G
* 10.1.3.50的6379从节点同步主节点一直失败

KMC监控如下：

12月8日 14点20分开始做分片迁移，6379主节点内存开始急剧上升

当时的IO情况也是逐渐恶化
### 2. 问题分析
* 针对当时内存急剧上升，可以定位为迁移过程导致，而并非业务写入引起，迁移中会将源节点的槽位和对应的key值迁出，并同时DEL迁移出的KEY<br>
> 具体可以参看：[Redis集群迁移原理](http://www.redis.io/commands/cluster-setslot)</br>
> 前方高能,如果阅读有障碍,请点击[英语救星](http://item.jd.com/1250616669.html)

* 针对当时IO急剧恶化，通过查看当时的日志，发现当时有大量的AOF日志重写，重写落地时导致IO上升。
 
### 3.问题解决建议
* 建议在做迁移前检查集群整体环境，包括集群是否正常，CPU、IO及内存负载情况，最好在做迁移分片前，对节点手动进行一次AOF重写操作(BGREWRITEAOF),防止在迁移时发生AOF重写。

* 当前AOF的保存模式的参数设置的是appendfsync everysec，可以根据具体需求的情况降级该参数为no，那么只有在redis正常关闭时才会触发AOF落地。

## Plus_2

> 关于从节点同步主节点反复失败的问题，重点关注复制积压缓冲区repl-backlog-size参数值的设置（默认是1MB），目前个人用户项目已经将该值为200MB，为了安全起见，可以根据实际情况估算该值2\*second\*write_size_per_second，这样可以保证绝大部分断线情况下都能用部分重同步来处理。

## Plus_3

> 主节点会显示的删除过期键，从节点不会将过期键删除，只有接到主节点发来的DEL命令之后，才会删除过期键。

## Plus_4

```
报错信息：
61254:M 17 Dec 18:29:55.130 # Connection with slave 10.1.3.49:6380 lost.
35973:C 17 Dec 18:30:35.908 * DB saved on disk
35973:C 17 Dec 18:30:36.357 * RDB: 385 MB of memory used by copy-on-write
61254:M 17 Dec 18:30:37.053 * Background saving terminated with success
61254:M 17 Dec 18:30:37.269 * Slave 10.1.3.49:6380 asks for synchronization
61254:M 17 Dec 18:30:37.269 * Full resync requested by slave 10.1.3.49:6380
61254:M 17 Dec 18:30:37.269 * Starting BGSAVE for SYNC with target: disk
61254:M 17 Dec 18:30:38.040 * Background saving started by pid 37740
61254:M 17 Dec 18:32:37.053 # Client id=21083 addr=10.1.3.49:51085 fd=40 name= age=120 idle=120 flags=S db=0 sub=0 psub=0 multi=-1 qbuf=0 qbuf-free=0 obl=11231 oll=740 omem=135130512 events=r cmd=psync scheduled to be closed ASAP for overcoming of output buffer limits.
61254:M 17 Dec 18:32:37.126 # Connection with slave 10.1.3.49:6380 lost.
37740:C 17 Dec 18:33:21.518 * DB saved on disk
37740:C 17 Dec 18:33:21.959 * RDB: 390 MB of memory used by copy-on-write
61254:M 17 Dec 18:33:22.629 * Background saving terminated with success
61254:M 17 Dec 18:33:23.506 * Slave 10.1.3.49:6380 asks for synchronization
61254:M 17 Dec 18:33:23.506 * Full resync requested by slave 10.1.3.49:6380
61254:M 17 Dec 18:33:23.506 * Starting BGSAVE for SYNC with target: disk
61254:M 17 Dec 18:33:24.280 * Background saving started by pid 39489
61254:M 17 Dec 18:35:25.024 # Client id=21101 addr=10.1.3.49:45839 fd=28 name= age=122 idle=122 flags=S db=0 sub=0 psub=0 multi=-1 qbuf=0 qbuf-free=0 obl=3394 oll=747 omem=134452656 events=r cmd=psync scheduled to be closed ASAP for overcoming of output buffer limits.
```

> 调整参数client-output-buffer-limit中的client-output-buffer-limit slave将它设置为失效，详细可以查找该参数的资料，config set client-output-buffer-limit "normal 0 0 0 slave 0 0 0 pubsub 33554432 8388608 60"。
>> 指令格式:client-output-buffer-limit <class> <hard> <soft> <seconds>",其中hard表示buffer最大值,一旦达到阀值将立即关闭连接,soft表示"容忍值",它和seconds配合,如果buffer值超过soft且持续时间达到了seconds,也将立即关闭连接,如果超过了soft但是在seconds之后,buffer数据小于了soft,连接将会被保留,其中hard和soft都设置为0,则表示禁用buffer控制.通常hard值大于soft。


## Plus_5

> 原来的数据类型主要是以string的键值类型为主,现在在测试环境中将它改造成hash类型，以此来达到优化内存的目的。

| hash key   | field | value |
| --- | --- | --- |      
| uid:134873 | uid:13487343 | value |
| 原来的key去掉后面两位数字<br> 包括数字不到2位的暂不予考虑，或者定义为uid:0也可以 | 原来的key | 原来的value |


>需要修改hash键值参数为hash-max-ziplist-entries 124。



