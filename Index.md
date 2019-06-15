# Index

## 背景

1. 时序数据具有很明显的数据特点，即数据是随着时间生长，但是对时间数据的一些标示基本是不变的，在LinDB这部分数据为Metrics+Tags；
2. 绝大多数的数据都是长常连续存在的；
3. 但是存在用户有时会打一些短时数据，这部分的数据的生存周期可能比较短，如在我们公司对Docker容器化的监控，由于容器IP是使用了动态IP，所以生命周期不是很长；
4. 对于一些短生命周期的数据，也会影响查询操作，特别是Group By查询，因为很多查询可能读的就是无用的Metadata，导致影响了查询结果；
5. 由于用户写了很多无用Tags，导致该Metrics被限流，影响了用户后续数据的写入，这时只能等到TTL完成或者改Metrics；

因此，基于上述原因，我们新设计了一个带有Version的Index+Metadata的存储结构，以支持Index比较容易的做TTL及临时对某个Metric做重新分配Index操作。

这部分主要分为2种类型的数据；
1. 作为Metadata来存储；
2. 对Metadata的数据索引数据，以加快过滤条件的查询；

## Metadata

Metadata会根据DB的分片来存储。

1. 每个Metircs的Metadata都会有一个Version，该Version可以直接用当前timestamp来定义；
2. 每次服务器重启Metric都会新构建一个新的Version，不会从磁盘上加载之前Version的信息；
3. 正常情况Metrics的Metadata都会在内存中，当会也会存在内存中TTL过期之后，再有数据写入也会生成一个新的Version；
4. 每个版本的变化，Tag ID生成都会重新分配；

所以一个Time Series的唯一性有Metric+Tags+Version来确定。

以一个Metrics的写入数据的周期为例，如下：

![medata version](images/metadata_version.png)

好处如下：
1. TTL操作比较方便，只需要看Version是否过期就可以；
2. 查询的时候也可以过滤Version来过滤掉一些不符合条件的Metadata；

坏处如下：
1. 对于一些长周期的数据，每个Version的数据基本是相同的；

但是正常情况下，一般只会有一个Version成活，除非服务器经常重启才会存在多个Version成活。

### Metrics(DB共享) 

| key              | value          | desc                      | 
| ---------------- | -------------- | ------------------------- | 
| Metrics Name | Metrics ID | Name->ID的映射关系，ID为自增的Int     | 

### Tags(Shard共享)

| key    | value     | desc                              | 
| ------ | --------- | --------------------------------- | 
| Tags   | Tags ID   | Tags->ID的映射关系，ID为自增的Int     | 

### 倒排索引

Tags的结构为Key/Value，一般查询的时候会对某些Tag进行过滤或者Group By操作。

整个倒排索引的结构如下：

![invert index](images/index_struct.png)

索引中的Tags ID的Bitmap目前使用[^RoaringBitMap]来存储，这样可以通过Bitmap强大的OR/AND操作过滤出最终想要的数据。

### 文件结构

所有数据都存储在底层KV Store中。

所有的string类型的数据，都存储在一个prefix-tree中，方便进行过滤查询，特别是最常用的前缀过滤。

#### 正向

只存储Metric->ID的关系，Metric Name可以通过Partition分散存储在不同的key的kv store中，value是metric->id的结构。

#### 反向

Key = Metric Id / Value = Metric反向数据

主要用Tags ID->Tags的数据，只要用于在做一些group by或者tag select操作的时候用，因为这部分的数据很难从索引中Rebuild出来。

反向存储还有一个作用是，万一索引文件损失可以Rebuild索引文件。

string的存储采用metric级的dictionary来存储，即一样的string只存一遍(string->id)，Tag的组合直接用id来存储，因为Tag在组合过程中很多Tag Value的值都是一样的，没有必要都存储一遍

结构如下：

![reverse file](images/reverse_file.png)

#### 索引

Key = Metric Id / Value = Metric索引数据

Tags-> Tags ID的关系直接通过当前内存中的Version信息来分配。

结构如下：

![invert index file](images/index_file.png)

## Reference

1. [Open TSDB](http://opentsdb.net)
2. [RoaringBitMap](http://roaringbitmap.org)