
# 方案

对于分布式存储的复制，业界普遍采用的是基于Paxos、Raft、ZAB等一致性协议，这些协议的过半确认会牺牲一定性能来严格保证数据的一致性。

LinDB面临的场景是写入量巨大，对数据一致性要求不是很高，也允许丢一定的数据。所以LinDB采用写入Leader成功即写入成功

写入Leader成功即成功有如下好处：

-   可以提高写入性能
-   集群可部署任意台机，而Paxos、Raft、ZAB等则要求至少3台

写入Leader成功即成功存在如下问题：

- 数据一致性的问题：一旦Leader挂了，选举出新的Leader，新Leader复制新的数据可能会覆盖老Leader已写入的数据
- 数据的丢失问题：一旦Leader挂了，还未发送到Follower的数据损坏了，则这部分数据则丢失了

所以LinDB就需要尽量解决上述问题，尽量保证数据不丢失

# 实现

目前我们采用多通道复制来实现上述方案

## 多通道复制协议

多通道复制如下图所示：

![replication](images/replication.png)

-   当server1作为leader时，启用1-wal这个通道，server1接收新的数据写入到1-wal通道中，并把1-wal通道中的数据复制到server2和server3的1-wal通道中
-   当server1挂了，选举出server2作为新的Leader时，启用2-wal这个通道，server2接收新的数据写入到2-wal通道中，并把2-wal通道中的数据复制到server3的2-wal通道中
-   当server1启动后，server1会把1-wal通道中还未复制给server2和server3的数据继续复制到它们对应的1-wal通道中。server2会把2-wal通道中数据补到server1的2-wal通道中

所以1-wal通道永远是server1向server2和server3复制，2-wal通道永远是server2向server1和server3复制，3-wal通道永远是server3向server1和server2复制

这样的复制方式解决了如下问题：

-   避免了数据不一致的问题：每个通道的数据仅仅有一个人负责数据的权威，所以不会有冲突问题
-   尽量避免数据丢失问题：只要老Leader中还未复制的数据没有丢，再次起来后还是会复制到其他副本的。如果老Leader中还未复制的数据丢失了则这部分数据就彻底丢失了

可以采用多通道复制的有一个前提：

-   允许数据乱序写入：数据写入了多通道后就失去了顺序性，LinDB面临的时序数据场景并不需要保证事务所以是可以乱序写入的。

## 复制过程

以上图Server1为Leader，3个Replication来复制1-WAL为举例来说：

当前Server1是该shard的Leader接受Client的写入，Server2和Server3都是Follower接受Server1的复制请求，此时1-wal通道作为当前的数据写入通道，
Server2和Server3此时可能落后于Server1。

![leader_replication](images/leader_replication.png)
  
Index说明：

-   每个通道的Append Index，表示该通道写入数据的位置
-   每个通道保留着每个Follower Consumer Index和Ack Index，分别表示每个Follower已消费的位置（虽已消费但是请求还在路上该位置还未确认消费成功）和消费已成功的位置
-   每个通道的Tail Index：表示所有Follower Ack Index的最小值，该Index之前的WAL可以被删除了

整个复制流程如下所示：

-   Leader中针对某个Follower的复制线程从Leader的wal中获取该Follower Consumer Index的数据发给Follower
-   Follower接收到数据后对比本地wal的AppendIndex是否等于Consumer Index

    -   如果等于则写入并将Consumer Index作为Ack Index返回给Leader（正常情况下）
    -   如果不等于，则将自己本地wal的AppendIndex返回给Leader
    
-   Leader接收到响应之后，判断Follower返回的Ack Index是否等于Consumer Index

    -   如果等于则更新该Follower的Ack Index（正常情况下）
    -   如果不等于，则分如下几种情况
    
        -   当Follower Ack Index小于Leader wal的Tail Index，说明Follower本地的AppendIndex过小，Leader已无该位置的数据了，所以需要Follower重置下自己的AppendIndex为Leader的Tail Index
        -   当Follower Ack Index大于Leader wal的AppendIndex，说明Follower本地的AppendIndex过大，Leader已无该位置的数据了，需要将Leader wal的AppendIndex提高到Follower Ack Index，
            同时将Follower的Consumer Index提高到Follower Ack Index
        -   当Follower在Leader wal的Tail Index和AppendIndex之间，则需要将Follower的Consumer Index重置为Follower Ack Index即可

假如此时Server1挂了，从Server2和Server3中选出新的Leader，如此时选为Server2为Leader

-   Server2就会开启2-wal复制通道，向server1和server3复制，由于当前server1挂了，所以暂时只往Server3复制，此时数据的写入通道为2-wal。
-   Server1启动恢复后，Server2会开启向Server1的2-wal复制通道，同时server1会将1-wal中剩余的还未向Server2和Server3复制的数据复制给他们。

## 单通道复制的顺序性

多通道复制总体来说是不保证顺序性的，更多情况下还是一直在使用某一个通道，该通道的复制还是要保证顺序性，有了顺序性我们更容易知道哪些数据已经被复制了哪些数据还未被复制。
要想保证复制过程的顺序性，需要保证以下几个环节的顺序性：

-   Leader复制请求的顺序性发送
-   Follower端对复制请求的处理是顺序性的
-   Leader端对复制请求的响应需要保证是顺序性的

做到上述几步基本可以保证复制的顺序性，虽然上述过程可以再优化，并不需要每一步都是顺序的，但设计上相对就复杂一些，简单起见，LinDB每一步都做了顺序性

**a 保证复制请求的顺序性发送**

- 在构建复制请求时必须要保证复制请求中的replicaIndex是单调递增的，通过单线程的ReplicaSender来实现server1到server2的复制请求的构建就可以保证是顺序性的。
目前客户端是使用Netty客户端，数据顺序写入到Channel中，Netty可以保证数据被顺序性的写入到TCP连接中。

**b Follower端对复制请求的处理是顺序性的**

- 首先是尽量保证server端对网络请求是非阻塞的

  server端使用Netty，保证Netty中的worker线程池只做请求的解析、响应的写入，不做其他业务逻辑，
  Netty对每个连接的读写请求解析保证是在同一个worker线程中执行，保证了server端解析出来的复制请求必然是顺序性的。
  
- 为了尽量不阻塞Netty的worker线程，需要将对请求的处理转交给server端的业务线程池

  此时可以对不同的业务(读、写、复制、心跳、meta信息获取或更新)使用不同的线程池来进行业务的隔离。
  
- 要保证复制的业务线程池对相同wal queue的复制是顺序处理的，可选策略如下
  1. 一个wal queue一个线程，线程数为shard*(复制因子-1)
  2. 一个shard一个线程，线程数为shard
  3. 一个database一个线程，线程数为database个数
  
  衡量下来的话暂定一个shard一个复制线程。也就是说Netty的worker线程解析出来的复制请求转交给该请求对应shard的复制线程去执行业务逻辑。
  
- Follower对响应的发送需要保证是顺序性的

  目前使用的Netty Server可以保证同一个连接的响应的处理是顺序性的
  

**c Leader端对复制请求的响应需要保证是顺序性的**

目前复制请求是异步请求，异步请求可以加快复制的速度，对于复制响应的Callback处理需要保证是单线程处理即可实现响应的顺序性处理。目前Netty的客户端实现是可以保证这一点的。


## Leader端异步请求的限流

客户端通过设置最大的异步请求数的数量来限制客户端的发送速率，如设置为10，即最大允许同时10个请求异步执行，超过10时就不再构建复制请求。

为了防止不再构建复制请求，这时就必须要做到：每个RPC请求必须要执行响应函数，这就要求以下2点：

-   RPC请求的正常处理函数, 处理过程如上述所描述;
-   RPC请求的异常处理函数

    -   要求每个异步RPC请求必须要有超时限制，这就要求RPC模块必须要有超时检测机制，一旦检测到超时调用该RPC请求的异常处理函数
    -   把该请求加入到失败队列中，等待后续的重试（因此在构建复制请求之前，先优先从失败队列中取出replicaIndex最小的复制请求进行重试）

