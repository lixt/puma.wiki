
# Puma
---

## Puma设计宗旨
* 数据库增量数据100%一致性的保证
* 为了100%数据一致性的保证，会在极少数时候出现极少数数据的重复，需要业务保证幂等操作
* 高实时性保证，同一机房延时控制在1s以内
* 面向数据库层面设计，而非数据库实例层面（与业务的隔离性保持相同）
* 高可用性，各个边界上都有ha方案的保证
* 高可运维性，提供接口与数据库管理系统进行联动，尽可能对业务保持透明

## Puma总体框架
![Puma框架图](https://github.com/lixt/puma/blob/alarm/utils/src/main/java/com/dianping/puma/utils/images/Puma%20Architecture.png)

总体的数据库增量消费流程如下：
* Puma服务器伪装成Mysql Slave节点，连接上Mysql服务器，接收binlog日志
* Puma服务器解析，过滤并存储数据库的增量变化
* Puma客户端连接到Puma服务器，进行数据库增量的消费

## Puma支持范围
Puma对于数据库的要求：
* Puma目前只支持Mysql数据库，后续会加入对于其他数据库的支持
* Mysql支持5.1 - 5.6版本，后续会对5.7版本进行支持

Puma对于数据库权限的要求：
* Select权限
* Replication Slave权限
* Replication Client权限

## Puma服务端设计
![Puma Server](https://github.com/lixt/puma/blob/alarm/utils/src/main/java/com/dianping/puma/utils/images/Puma%20Server.png)
* Relicator，以socket通信连接上Mysql服务器，以主从同步的协议接受binlog日志
* Parser，设计初始参考了[https://github.com/whitesock/open-replicator](Open Replicator)
* Filter，过滤掉不关心的数据库和表，节约之后的存储空间
* Store，提供了内存和文件两种方式。实时业务走内存模式，文件模式则给客户端rollback提供了更大的时间选择度。
