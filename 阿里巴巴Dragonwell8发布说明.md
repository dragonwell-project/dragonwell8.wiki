# Alibaba Dragonwell 8.8.9-GA
```
openjdk version "1.8.0_302"
OpenJDK Runtime Environment (Alibaba Dragonwell 8.8.9) (build 1.8.0_302-b01)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell 8.8.9) (build 25.302-b01, mixed mode)
```
## Bug fix
- [#262](https://github.com/alibaba/dragonwell8/issues/262) 修复wisp小概率下进入调度死循环(现象为调度线程无压力下cpu利用率仍然飚高)



# Alibaba Dragonwell 8.8.8-GA
```
openjdk version "1.8.0_302"
OpenJDK Runtime Environment (Alibaba Dragonwell 8.8.8) (build 1.8.0_302-b1)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell 8.8.8) (build 25.302-b1, mixed mode)
```
## Features
- [#246](https://github.com/alibaba/dragonwell8/issues/246) 使用librsocket.so库支持RDMA网络, 以selector provider形式提供
- [#237](https://github.com/alibaba/dragonwell8/issues/237) 支持rcm接口获取root租户的活跃id
- [#213](https://github.com/alibaba/dragonwell8/issues/213) 异步wisp文件IO的支持
## Bug fix
- [#236](https://github.com/alibaba/dragonwell8/issues/236) 修复wispTask状态异常导致潜在的丢锁问题
### Base JDK
- OpenJDK8u302-ga

# Alibaba Dragonwell 8.7.7-GA
```
openjdk version "1.8.0_292"
OpenJDK Runtime Environment (Alibaba Dragonwell 8.7.7) (build 1.8.0_292-b1)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell 8.7.7) (build 25.292-b1, mixed mode)
```
## Features
- [#228](https://github.com/alibaba/dragonwell8/issues/228) 包含8u292中对AARCH64平台的支持。删除了之前版本中的AARCH64相关代码。
- 本次的版本中AARCH64平台下的Wisp暂时不支持。
## Bug fix
### Base JDK
- OpenJDK8u292-ga

# Alibaba Dragonwell 8.6.6-GA
```
openjdk version "1.8.0_282"
OpenJDK Runtime Environment (Alibaba Dragonwell 8.6.6) (build 1.8.0_282-b1)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell 8.6.6) (build 25.282-b1, mixed mode)
```
## Features
- [Wisp]  不再支持Threadmxbean接口
- [Wisp] [#204](https://github.com/alibaba/dragonwell8/issues/204) 更强抢占语义
- [RCM] [#206](https://github.com/alibaba/dragonwell8/issues/206) 增加RCM MXbean 监控
## Bug fix
- [Wisp] [#218](https://github.com/alibaba/dragonwell8/issues/218) 修复爬协程栈可能导致hang住的严重问题
- [Wisp] 修复可能触发的C1 Crash问题
### Base JDK
- OpenJDK8u282-ga
# Alibaba Dragonwell 8.5.5-FP1
```
openjdk version "1.8.0_275"
OpenJDK Runtime Environment (Alibaba Dragonwell 8.5.5) (build 1.8.0_275-b2)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell 8.5.5) (build 25.275-b2, mixed mode)
```
### Bug修复
- [Issue 157](https://github.com/alibaba/dragonwell8/issues/157) Proper unsupported notification in arm

# Alibaba Dragonwell 8.5.5-GA
```
openjdk version "1.8.0_275"
OpenJDK Runtime Environment (Alibaba Dragonwell 8.5.5) (build 1.8.0_275-b1)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell 8.5.5) (build 25.275-b1, mixed mode)
```
## 特性
### 基础JDK
- 升级到OpenJDK8u275-ga
### 支持AArch64
- Backport AArch64 supports
- AArch64版本暂不支持Wisp
- AArch64版本暂不支持多租户
### GC优化
- [Issue 154](https://github.com/alibaba/dragonwell8/issues/154) Backport JDK-8204524: Optimize memory barrier instructions in object copy in G1 and parNew (AArch64)
- [Issue 148](https://github.com/alibaba/dragonwell8/issues/148) Backport JDK-8204947: Optimize work stealing of GC threads
- [Issue 146](https://github.com/alibaba/dragonwell8/issues/146) Backport JDK-8205921: Optimize work stealing of GC threads
- [Issue 155](https://github.com/alibaba/dragonwell8/issues/155) Backport 8164948: Add memory barrier instruction in G1 (AArch64)
### Bug修复
- [Issue 154](https://github.com/alibaba/dragonwell8/issues/154) Backport 8204524: Remove memory barriers in copy operations for G1 and ParNew (AArch64)
- [Issue 155](https://github.com/alibaba/dragonwell8/issues/155) Backport 8164948: Place memory barriers for G1 heap region access (AArch64)
### Wisp
- [Issue 132](https://github.com/alibaba/dragonwell8/issues/132) Wisp2中支持使用CPU时间相关的ThreadMXBean接口 
- [Issue 143](https://github.com/alibaba/dragonwell8/issues/143)  支持阻塞模式的NIO的读写切换
- [Issue 124] 修复处理EOF错误导致全转下行为不一致
# Alibaba Dragonwell 8.4.4-GA
```
openjdk version "1.8.0_262"
OpenJDK Runtime Environment (Alibaba Dragonwell 8.4.4) (build 1.8.0_262-b10)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell 8.4.4) (build 25.262-b10, mixed mode)
```
## 特性
### [Wisp 协程](https://github.com/alibaba/dragonwell8/wiki/Wisp%E6%96%87%E6%A1%A3)
- [Issue 113](https://github.com/alibaba/dragonwell8/issues/113)
### JFR
- 移除 JFR 老的实现
  - [Issue 108](https://github.com/alibaba/dragonwell8/issues/108)
- 移植 JEP 349: JFR Event Streaming 以及相关的 Issues
  - [Issue 112](https://github.com/alibaba/dragonwell8/issues/112)
### 基础JDK
- [Issue 108](https://github.com/alibaba/dragonwell8/issues/108) 升级到OpenJDK8u262-ga
### GC优化
- [Issue 154](https://github.com/alibaba/dragonwell8/issues/154) Backport JDK-8204524: 优化G1和ParNew的对象拷贝操作中的内存屏障 (AArch64)
- [Issue 148](https://github.com/alibaba/dragonwell8/issues/148) Backport JDK-8204947: 优化GC多线程work stealing
- [Issue 146](https://github.com/alibaba/dragonwell8/issues/146) Backport JDK-8205921: 优化GC多线程work stealing
- [Issue 155](https://github.com/alibaba/dragonwell8/issues/155) Backport 8164948: 增加G1区域访问的内存屏障 (AArch64)
# Alibaba Dragonwell 8.3.3-GA
```
openjdk version "1.8.0_242"
OpenJDK Runtime Environment (Alibaba Dragonwell 8.3.3) (build 1.8.0_242-b98)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell 8.3.3) (build 25.242-b98, mixed mode)
```
## 特性
### 多租户
- [Issue 87](https://github.com/alibaba/dragonwell8/issues/87), [Issue 95](https://github.com/alibaba/dragonwell8/issues/95) 添加了新的资源管控（RCM）框架，位于com.alibaba.rcm包中。
- [Issue 84](https://github.com/alibaba/dragonwell8/issues/84), [Issue 90](https://github.com/alibaba/dragonwell8/issues/90), [Issue 91](https://github.com/alibaba/dragonwell8/issues/91) 从阿里巴巴AJDK移植了多租户框架到Alibaba Dragonwell JDK
  - 提供了针对CPU、内存两种资源的管控能力
  - 提供了数据隔离的API
### 基础JDK
- [Issue 92](https://github.com/alibaba/dragonwell8/issues/92) 升级到OpenJDK8u242-ga
### 问题修复
- [Issue 79](https://github.com/alibaba/dragonwell8/issues/79) 修复了GCC 7.4版本编译器兼容性问题
- [Issue 82](https://github.com/alibaba/dragonwell8/issues/82) 修复了fastdebug版JDK编译失败的问题
- [Issue 80](https://github.com/alibaba/dragonwell8/issues/80) 添加了github workflow来针对每个pull request执行编译和sanity test。
- [Issue 85](https://github.com/alibaba/dragonwell8/issues/85) 修复了make.sh和`sh`不能一起工作的问题

# Alibaba Dragonwell 8.2.2-GA
```
openjdk version "1.8.0_232"
OpenJDK Runtime Environment (Alibaba Dragonwell 8.2.2-b82) (build 1.8.0_232-b09)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell 8.2.2-b82) (build 25.232-b09, mixed mode)
```

## 特性
### JFR
- 增加 Object Profiling 的支持，使用`-XX:FlightRecorderOptions=sampleobjectallocations=true`开启这个功能。在当前版本中，这个特性会对C2分配的新对象（实例或者数组）进行采样，在命中采样间隔时会发送相应的 JFR 事件（OptoInstanceObjectAllocation/OptoArrayObjectAllocation）对命中的新对象分配进行追踪。用户可以使用 JMC 分析对象创建的热点路径。更多的细节请参考用户指南。

## 问题修复
- [Issue 74](https://github.com/alibaba/dragonwell8/issues/74) [JFR] Fix build issues caused by object allocation profiling on Windows/Mac
- [Issue 73](https://github.com/alibaba/dragonwell8/issues/73) [Misc] Build fails after rebasing 8u232, fix it by porting 8202353 from upstream
- [Issue 72](https://github.com/alibaba/dragonwell8/issues/72) [Misc] Update the cacerts file

# Alibaba Dragonwell 8.1.1-GA
```
openjdk version "1.8.0_222"
OpenJDK Runtime Environment (Alibaba Dragonwell 8.1.1-b67) (build 1.8.0_222-b10)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell 8.1.1-b67) (build 25.222-b10, mixed mode)
```

## 问题修复
- [Issue 54](https://github.com/alibaba/dragonwell8/issues/54) Fix Windows/mac build issues from G1ElasticHeap
- [Issue 53](https://github.com/alibaba/dragonwell8/issues/53) [JWarmUp] port JWarmUp to Mac os
- [Issue 52](https://github.com/alibaba/dragonwell8/issues/52) Disable JFR support in windows/Mac build
- [Issue 51](https://github.com/alibaba/dragonwell8/issues/51) [JWarmUp] support windows build
- [Issue 47](https://github.com/alibaba/dragonwell8/issues/47) [Enhancement] rebase to OpenJDK 8u222-b10 (GA)
- [Issue 46](https://github.com/alibaba/dragonwell8/issues/46) [GC] Port G1ElasticHeap to dragonwell
- [Issue 45](https://github.com/alibaba/dragonwell8/issues/45) [Bug] Mini-heapdump might be the default mode when FGC happens

## 特性
### G1ElasticHeap
- G1下可以动态的归还物理内存，降低Java进程memory footprint，增加参数-XX:+G1ElasticHeap，详情请参阅用户手册

### JWarmup
- 支持通过 jcmd 调用 JWarmup APIs
- 用法: jcmd JWarmup <pid> [options]
- JVM选项包括：
  - -notify: 通知JVM应用启动已经完成
  - -check: 检查JWarmup提交的最后一次编译是否结束
  - -deopt: 通知JVM对warmup方法进行de-optimize
  - -help: 打印帮助信息

### 多平台支持
- windows/mac平台可以正常编译
- 提供windows下experimental build

# Alibaba Dragonwell 8.0.0-GA
```
openjdk version "1.8.0_212"
OpenJDK Runtime Environment (Alibaba Dragonwell 8.0.0-b48) (build 1.8.0_212-b04)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell 8.0.0-b48) (build 25.212-b04, mixed mode)
```

## 问题修复
- [Issue 33](https://github.com/alibaba/dragonwell8/issues/33) 同步OpenJDK上游212u-b04
- [Issue 25](https://github.com/alibaba/dragonwell8/issues/25) 修正make.sh，补充版本信息
- [Issue 5](https://github.com/alibaba/dragonwell8/issues/5) 修复在Debug版本中失败的JFR测试用例 TestThreadAllocationEvent.java
- [Issue 6](https://github.com/alibaba/dragonwell8/issues/6) 增加JFR UnlockCommercialFeatures参数的兼容性支持
- [Issue 29](https://github.com/alibaba/dragonwell8/issues/29) 增加Mozilla证书
- [Issue 30](https://github.com/alibaba/dragonwell8/issues/30) [Issue 34](https://github.com/alibaba/dragonwell8/issues/34) 更新版本号
- [Issue 11](https://github.com/alibaba/dragonwell8/issues/11) Backport JDK-8217359: 修复在 ConvI2LNode::Ideal 进行的代码变换后 C2 crash 的问题
- [Issue 13](https://github.com/alibaba/dragonwell8/issues/13) Backport JDK-8010500: [parfait] 在hotspot/src/share/vm/opto/loopnode.hpp中可能发生的空指针引用

# Dragonwell 8.0-preview
```
openjdk version "1.8.0_202"
OpenJDK Runtime Environment (Dragonwell 8.0-preview) (build 1.8.0_202-b27)
OpenJDK 64-Bit Server VM (Dragonwell 8.0-preview) (build 25.202-b27, mixed mode)
```
## 特性
### 垃圾回收
- 使用CMS (-XX:+UseConcMarkSweep) 作为默认GC策略。
### JFR (Java Flight Recorder)
- 从JDK11中backport到了Dragonwell-8版本中
- 添加了EnbleJFR命令行选项，默认关闭，用于彻底隔离JFR相关逻辑，只有添加-XX:+EnableJFR到JVM命令行才可以使用JFR特性。
### Serviceability支持
- jmap的dump子命令支持“mini”选项，可以在做heapdump时忽略掉原始类型数组的内容，详情请参考jmap工具的帮助信息。
- 增加参数PrintYoungGenHistoAfterParNewGC用于打印一次ParNew GC之后young区对象的histogram。该参数可以用jinfo动态打开
- 增加参数PrintGCRootsTraceTime用于打印一次ParNew GC的具体耗时，主要用于排查长的ygc问题。该参数可以用jinfo动态打开关闭
- 增加了参数ArrayAllocationWarningSize，默认值为512M。当分配的对象大小超过该值的时候，标准输出里会显示分配的堆栈。该参数可以通过jinfo动态修改
### JWarmup
- 增加参数CompilationWarmUpRecording启用JWarmUp的记录模式，在指定的时间后，JVM会生成JWarmUp profile，包含JVM中的已加载类及热点方法。
- 增加参数CompilationWarmUp启用JWarmUp的预热编译模式，根据指定的JWarmUp profile加载之前记录的热点方法，通过API可以通知JVM预热编译热点方法。
- JDK中提供com.alibaba.jwarmup.JWarmUp类，应用可以使用该JAVA API控制JWarmUp，例如通知JVM开始WarmUp编译，检查编译情况，通知JVM退优化预热编译的方法。
## 问题修复
- D13711 修复了在旧版本Linux上面DNS反解过慢的bug。
- 修正在gc打印时的metaspace的显示错误，原本的gc打印不会在一次Full GC之后显示metaspace的改变。