本文将介绍如何修改应用、中间件等Java代码和配置来使用多租户特性。
针对版本: Alibaba Dragonwell 8.3.3 及更高

# 1, 特性简介
在有些场景中，Java应用并非作为单一业务用途的程序存在的，而是作为一个平台存在。
在这类Java应用上面，通过动态类加载机制把和应用无关、但是遵循一定编程接口规范、和Java字节码技术兼容的软件模块加载到应用进程，并运行其中
## 1.1, 适用场景
## 1.2, 实现原理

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