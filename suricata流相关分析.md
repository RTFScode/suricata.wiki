## 完全解读suricata流初始化，let's fuck it now~
- 源文件：
flow.c
- 入口函数：
void FlowInitConfig(char quiet)
- 初始化逻辑：
全局变量`FlowConfig flow_config;`中是有关flow的信息。  
1. `flow_memuse`记录flow的内存使用情况，是一个原子变量，关于内存记录还有一个全局的总的内存记录变量`global_mem`。  
2. 使用内存对齐的分配方式申请哈希表结构的内存`flow_hash = SCMallocAligned(flow_config.hash_size * sizeof(FlowBucket), CLS);`。  
3. 预先申请一部分`flow`,放在空闲队列`flow_spare_q`中，这样做的目的是为了提高性能，减少系统内存分配，其中空闲队列是采用头插的方式放入。  
4. 初始化流超时时间，接口为`FlowInitFlowProto()`,初始化的结果存放在全局变量`flow_timeouts_normal`和`flow_timeouts_emerg`这两个数组中。

- 流处理逻辑：
流的更新和新建在源文件`flow-worker.c`中，对于数据包建流的入口在`FlowWorker()`函数中的`FlowHandlePacket()`中`FlowGetFlowFromHash()`。  
1. 通过数据包上的`hash`值定位到相应的桶。  
2. 这里分为三种情况
    a.桶上没有流存在------>新建流  
	b.桶上存在流，但是没有这个数据包的流---->新建流  
	c.桶上存在流，找到这个数据包的流------>更新流  
3. 主要的函数有两个`FlowGetNew()`新建流，`FlowCompare()`查找桶上是否已经存在属于这个数据包的流

- 流释放：
流释放主要有两个地方，一个是在流超时时的释放，还有一个就是程序结束时对管理flow这块内存的释放。  
1. 超时释放：他是注册再流管理线程上的，源文件`flow-manager.c`中`FlowManager()`函数是入口函数，这里牵扯到流stream的重组和包池等，后续进行分析。  
2. 流管理结构的销毁是在`suricata`程序退出的时候调用`PostRunDeinit()`函数进行销毁，具体销毁在后续会进行分析。
