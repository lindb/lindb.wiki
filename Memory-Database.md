# Memory Database

## 背景
1. LinDB的数据模型是Metrics+Tags+Timestamp+Fields，即Metrics+Tags可以确定一个Time Series(TSID),
   TSID对应的数据随着时间变化而变化，即Timestamp+Fields这部分数据；
2. 如果按LSM Tree(LevelDB)这样的设计来存储数据的话其实不是很高效，即Memeory Table + Immutable Memory Table切换来写文件的话，原来在Memeory Table构建的Metrics+Tags的数据不能重用；
3. Tags有时会有乱写的问题，那怎么来做好数据的治理，即需要对内存有一定的保护操作，即对于某个Metrics下的Tags组合只能存在有限的组合数为热写入；

数据特点如下图：
![metric_data](images/metrics_data.png)

因此，我们需要一个内存结构来存储Time Series(TSID) + Data(Timestmap+Fields)，并且Time Series(TSID)这部分的数据可以常驻在内存中，根据数据写入时间定期把Data部分的数据写到底层的KV Store中。

需要注意如下几点:
1. Time Series(TSID)一定时间内已经没有新的数据写入，需要定期清理掉这部分数据；
2. 如果占用太多内存，这时需要放慢写入，一但到达极限内存占用，则需要拒绝写入；