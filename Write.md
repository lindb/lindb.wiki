# Write
![Write](images/write_overview.png)

1. 支持TCP/HTTP 2种方式的写入；
2. Broker接收所有Client的写入操作，Client->Broker写入过程为无状写；
3. Broker根据目标DB的Metadata信息，根据Metric下的Tags组合来做Sharding操作，把数据打散写入到Stroage节点；
4. Storage节点只接收Broker过来的数据；

注意: 本节主要阐述整个写入过程，集群数据的多副本之间的复制在[Replication](https://github.com/eleme/lindb/wiki/Replication)中阐述。

## Client

HTTP: 可以直接通过域名绑定到Broker集群直接通过Broker提供的HTTP接口来进行写入；

TCP: 如果用户写入量很大或者对性能要求比较明感，可以使用TCP的方式写入；
1. Broker提作一个基本HTTP接口的服务发现功能，Client可以通过这个接口来探活当前有多少Broker节点存活；
2. Client可以通过直连存活的Broker节点进行发送数据；

Client只要发送数据成功，就说明Client写入是成功的。

## Broker

1. 接收Client写入；
2. 为了提高数据的可靠性，在DB这层可以设置是否在Broker层写WAL；
   * 有WAL: 写入WAL成功，返回成功；
   * 无WAL: 写入内存队列成功，返回成功；
3. 后台异小任务来消费WAL或者内存队列中的数据，并根据Tags组合和Metadata把数据Sharding到相应的目标存储节点；
4. 需要做到DB级别的隔离性，即某个DB写入的阻塞不应该影响别的DB的写入；
5. 如果开启了WAL功能，当存储集群不可用的时间，启到暂存数据的作用，不影响Client的写入，但是最新的数据不能被查询到；

## Storage

1. 接收Broker写入；
2. 数据会先写入到存储节点相应的Memory Storage中，当Memory中的数据到达一定情况的时候把内存中的数据写到磁盘上；
3. 数据一但写入到Memory Storage之后就可以被查询到；
4. Storage会按时间片来生成相应的WAL，以做到可以根据时间片来Flush数据，以减少因Flush生成大量的小文件，给系统带来一些负面的影响；

注意: 本节主要阐述整个写入过程，详细的Storage存储在[Storage](https://github.com/eleme/lindb/wiki/Storage)中阐述。

## 注意点

1. 整个过程数据可能会存在失丢的情况；
2. 存在Client写入成功，但是由于写入的数据非法导致的丢失；
