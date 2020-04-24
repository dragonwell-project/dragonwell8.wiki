本文将介绍如何修改应用、中间件等Java代码和配置来使用多租户特性。
针对版本: Alibaba Dragonwell 8.3.3 及更高

# 1, 特性简介
在有些场景中，Java应用并非作为单一业务用途的程序存在的，而是作为一个平台存在，在他上面运行着一些更加轻量的应用或函数。
在这类Java应用上面，一般通过动态类加载机制把和应用无关、但遵循一定编程接口规范、和Java字节码技术兼容的软件模块（可以是从Java、Scala、Kotlin等语言编译而来）加载到应用进程，并运行其中的业务逻辑，一个典型的例子是Tomcat的动态加载机制。

这类架构有一个缺点：就是平台型Java应用缺乏对其上轻量应用所使用资源的管控能力。容易出现某个应用占用过多资源——比如CPU时间——而导致其他同进程应用无法响应。
JDK多租户技术的目的就是为平台型Java应用提供一个细粒度资源管控的能力。

## 1.1, 适用场景
多租户技术的目的是为基于JVM技术栈的PaaS、SaaS、FaaS应用平台提供的底层资源管控能力；
并不是为了普通单目的业务应用设计的，也不会让此类Java应用受益。

## 1.2, 实现原理
[[/images/tenant-arch.png|Multi-tenant Architecture]]
Alibaba Dragonwell多租户技术通过在JDK中创建虚拟的进程内容器“租户”，来让JVM可以识别出运行时代码所持有的资源组。

# 2, 基本用法
## 使用多租户特性只需要下面两步：
- 修改JVM参数添加多租户相关选项；
- 修改使用应用、中间件等组件的Java代码，把相关代码逻辑改到租户中运行。

## 2.0, 初始化cgroup（如果需要CPU资源支持）

如果不需要CPU资源支持(-XX:+TenantCpuThrottling)可以跳过这一步
本步骤需要安装libcgroup-tools这个rpm包
一般情况下使用下面命令可以初始化cgroup
`sudo <jdk_home>/bin/jgroup -g <group> -u <user>`
- <user>，<group>是执行多租户Java进程的Linux用户对应的Linux用户名和组。
- 一般需要sudo权限了来操作cgroup
如果下面命令能正常执行就证明初始化成功了
`<jdk_home>/bin/java -XX:+MultiTenant -XX:+TenantCpuThrottling -version`
如果无法执行成功，可以用下面命令调试下看看哪一步出错
```
export JGROUP_DEBUG=true
<jdk_home>/bin/java -XX:+MultiTenant -XX:+TenantCpuThrottling -version
```
> 不同集群cgroup配置五花八门，配置错误的也不在少数，请先参考文档保证cgroup配置正确 https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/6/html/resource_management_guide/ch01

## 2.1, 修改JVM参数添加多租户支持
Dragonwell 8.3.3中添加了一些新的JVM参数用来精细的控制多租户特性的行为，应用可以根据需要打开、关闭部分的资源控制特性。
| JVM选项 | 说明 | 必填？|
|---|---|---|
| -XX:+MultiTenant | 打开多租户功能，必须添加此参数才能使用任何多租户功能 | 是 |
|-XX:+TenantHeapThrottling | 启用租户内存资源隔离，必须和-XX:+UseG1GC配合使用，不能和CMS、PS等GC策略搭配使用 | 否|
|-XX:+TenantCpuThrottling | 启用租户CPU资源控制，基于Linux cgroup实现，需要安装libcgroup、libcgroup-tools才可以工作，如果使用RPM方式安装AJDK8，会自动处理依赖 | 否 |
| -XX:+TenantDataIsolation | 启动系统静态变量隔离功能，JDK里面效果上静态的变量（static变量，threadlocal变量)将会被按照租户隔离，不同租户看到的是不同静态变量的副本，应用代码的静态变量不受影响; JDK的properties也会被按租户隔离，租户里调用System.setProperty不会影响其他租户 | 否 |

## 2.2, 将受控代码移入租户
平台型Java应用需要使用多租户API，通过编程的方式配置受控代码可以使用的资源上限，并把受控代码包装起来执行，这样受控代码才消耗的资源才可以被管控起来。
Dragonwell 8.3.3提供了一套新的API位于`com.alibaba.tenant` 和`com.alibaba.rcm`包内，用来把代码放到租户空间执行，后面会详细介绍。
下面是一个简单的HelloWorld例子
```
Iterable<Constraint> constraints = Stream.of(ResourceType.CPU_PERCENT.newConstraint(40),
                                             ResourceType.HEAP_RETRAINED.newConstraint(64 * 1024 * 1024))
                                         .collect(Collectors.toList());
ResourceContainer tenant = TenantContainerFactory.instance().createContainer(constraints);
Runnable task = ()->{
    System.out.println("Hello from tenant container!");
}
tenant.run(task);
```
上面的task是一段Java逻辑，可以看作受控的轻量级应用代码，`tenant.run(task)`调用将会在当前线程执行这段代码，并且控制它消耗的CPU资源不超过单核心的40%，最大内存资源不超过64MB。

# RCM API
Alibaba Dragonwell提供了一套抽象的管控受控代码执行的框架，我们称之为RCM框架（Resource Control Management），他为平台型应用提供了同意的抽象接口，多租户功能（MultiTenant）是针对RCM框架的一个具体实现。

# ResourceContainer和TenantContainer


# 资源管控实战
## 创建多租户TenantContainer
代码可以能通过静态方法`TenantContainer.create()`来创建租户对象，示例代码如下
```
TenantContainer tenant = TenantContainer.create(new TenantConfiguration()
                              .limitMemory(64 * 1024 * 1024)
                              .limitCpuShares(1024));
```

## 将代码移入租户空间执行
多租户JVM启动之后并不会自动创建任何租户，如果没有显示的调用TenantContainer.run，所有的Java代码运行于默认的非租户空间，我们称之为“ROOT租户”，这些代码是不受多租户资源管控的。
ROOT租户和一般租户的分界线就在`TenantContainer.run(Runnable task)`中task参数的run方法，如下面代码所示：
```
/*租户外*/
tenant.run (
    ()-> {
         /*租户内*/
    }
}
/*租户外*/
```

## 已经运行起来的ROOT租户的线程attach进一般租户
已经运行起来的线程，只能通过`TenantContainer.run()`把应用的代码逻辑放到租户空间执行，这个方法实现上是修改了当前线程对象的一些状态（在JVM中，java层不可见），使得在`TenantContainer.run()`这个方法执行期间所有资源消耗挂靠在该租户上。
```
Thread t = new Thread(
    ()->{
        tenant.run(
            ()-> {
                /*这个作用域的代码将被Root租户创建的线程t执行，并且运行在tenant租户里，受tenant租户的资源管控*/
            });
    });
t.start();
```
> 目前禁止嵌套执行TenantContainer.run()方法，不能从租户A的run方法里面调用租户B的run方法。

## 完全在租户内执行的线程
如下面代码所示的线程创建出来后就会一直租户空间执行，一般Java线程的入口Thread.run()会被多租户功能修改掉。
```
tenant.run(
    ()-> {
         Thread threadInTenant = new Thread(task);
         threadInTenant.start(); /* threadInTenant这个线程会一启动就在租户tenant里运行 */
    });
```

## 从租户内临时切换到ROOT租户执行一段代码
从租户内临时切换到ROOT租户执行一段代码
```
tenant.run(()-> {
    /*租户内*/
    TenantContainer.primitiveRunInRoot(()->{
        /*这里面的代码会临时切换到ROOT租户执行，所消耗资源不会算在当前租户*/
    });
    /*租户内*/
   long data = TenantContainer.primitiveRunInRoot(()->{
        /*这里面的代码会临时切换到ROOT租户执行，所消耗资源不会算在当前租户*/
        return 0;
   });
   /*租户内*/
});
```
