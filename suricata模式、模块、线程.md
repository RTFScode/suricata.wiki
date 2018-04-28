## `suricata`模块化处理
- 模式
```
//通过下标标记抓包驱动的运行模式
static RunModes runmodes[RUNMODE_USER_MAX];
//RunModes的结构是
typedef struct RunModes_ {
	/*
	*	&(runmodes[RUNMODE_PCAP_DEV].runmodes[runmodes[RUNMODE_PCAP_DEV].[no_of_runmodes]])
	*	就表示一个具体的运行模式
	*/
	int no_of_runmodes;//表示一种抓包驱动下已经注册的运行模式个数
    RunMode *runmodes;//RunMode结构记录worker等运行模式
} RunModes;
//其中Runmode的结构是：
typedef struct RunMode_ {
    /* the runmode type */
    int runmode;
    const char *name;
    const char *description;
    /* runmode function */
    int (*RunModeFunc)(void);
} RunMode;
```
 在运行模式的注册中，每一种抓包模式下都有三种模式，分为`autofp,single,worker`，通过下面这个表达式就是定位到具体的运行模式
```
RumMode *mode = &(runmodes[RUNMODE_PCAP_DEV].runmodes[runmodes[RUNMODE_PCAP_DEV].no_of_runmodes])
```
这个`mode`可以取到运行模式对应的函数`RunModeFunc`.

- 模块
  - 在`PostConfLoadedSetup()`中注册了所有的运行模块

  - 在`RunModeDispatch()`是在加载配置文件之后，确定了运行模式后，就可以获取到对应的`mode`,函数中通过`mode->RunModeFunc();`来运行相应模式的函数
  - 模块注册是按照顺序来的，挂载在线程管理结构的`tm_slots`链表中，以`pcap`为例，模块顺序是`ReceivePcap,DecodePcap,FlowWorker,RespondReject`,流管理模块是单独的模块用来管理所有线程，在`RunModeDispatch()`函数最后进行注册。
- 线程
  - suricata支持多线程，多线程的工作模式和suricata的autofp，single，worker模式有关，其中autofp是最为高效且复杂的，这里介绍一下worker模式下的工作。
  - 多个核对应多个网卡进行抓包，核和网卡是一一对应，数据包会被放在一个共享内存中，多个线程去这块内存中获取数据包进行处理，worker模式下，取到数据包后会走完所有的处理流程。
  - 每个处理线程中都注册了所有模块的处理函数，在模块介绍中有说明。