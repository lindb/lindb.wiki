
#Overview
![Overview](images/overview.png)

## Broker Cluster
1. 接收用户的读写请求；
2. 元数据的管理，包括集群、数据库等元数据；
3. 作为协调者来管理Storage Cluster的状态信息；
4. 作为计算层聚合Storage查询返回的数据；
5. 把一些任务操作下发到etcd cluster;

## Storage Cluster
1. 存储所有数据包括数据及索引；
2. 做一些简单的聚合操作；
3. 监控etcd中的任务事件；
4. 定期上报自己的状态到etcd;

## ETCD Cluster
1. 存储元数据，如数据库的配置；
2. 状态信息，如Broker/Storage集群各节点的状态；
3. 协调任务状态管理；