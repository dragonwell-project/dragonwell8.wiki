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
##
使用多租户特性只需要下面两步：
- 修改JVM参数添加多租户相关选项；
- 修改使用应用、中间件等组件的Java代码，把相关代码逻辑改到租户中运行。
1.0, 初始化cgroup（如果需要CPU资源支持）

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