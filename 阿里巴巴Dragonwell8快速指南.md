Alibaba Dragonwell 8快速指南

Alibaba Dragonwell是OpenJDK的下游(friendly fork)，使用了和OpenJDK一样的licensing。从Alibaba Dragonwell 8.12.13开始，提供了两个版本可供用户选择：

* Alibaba Dragonwell Standard Edition(标准版):  基于OpenJDK上游，包含更多的提高，比如：bug-fixing, security patches, tooling support等。
* Alibaba Dragonwell Extended Edition(扩展版):  标准版之上的增强版，包含了大量的面向云计算环境优化的定制特性，这些特性都在Alibaba生产环境得到大规模验证。

Alibaba Dragonwell 8的标准版和扩展版都通过了Eclipse AQAvit的质量测试基准，确保提供给用户稳定的，高质量的Java运行引擎。
Alibaba Dragonwell 8标准版通过了Java SE 8 Compatibility Test Suite(JCK tests)测试基准。

# 版本规范
## 标准版(Standard Edition)
标准版安装包命名规范遵循下面格式：
Alibaba_Dragonwell_Standard-jdk_\<Alibaba Dragonwell level>\_\<architecture>\_\<operating system>.\<extension>
例如，对于Linux/aarch64平台，Alibaba Dragonwell version 8.12.13的安装包名字为：
Alibaba_Dragonwell_Standard_jdk-8.12.13_aarch64_linux.tar.gz

可以运行java -version来校验你是否使用的是Aliaba Dragonwell标准版。下面是一个例子：
```
openjdk version "1.8.0_345"
OpenJDK Runtime Environment (Alibaba Dragonwell Standard Edition 8.12.13) (build 1.8.0_345-b01)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell Standard Edition 8.12.13) (build 25.345-b01, mixed mode)
```
## 扩展版(Extended Edition)
扩展版安装包命名规范遵循下面格式：
Alibaba_Dragonwell_Extended-jdk_\<Alibaba Dragonwell level>\_\<architecture>\_\<operating system>.\<extension>
例如，对于Linux/aarch64平台，Alibaba Dragonwell version 8.12.13的安装包名字为：
Alibaba_Dragonwell_Extended_jdk-8.12.13_aarch64_linux.tar.gz

用户可以运行java -version来校验你是否使用的是Aliaba Dragonwell扩展版。下面是一个例子：
```
openjdk version "1.8.0_345"
OpenJDK Runtime Environment (Alibaba Dragonwell Extended Edition 8.12.13) (build 1.8.0_345-b01)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell Extended Edition 8.12.13) (build 25.345-b01, mixed mode)
```
# 下载安装包
[Alibaba Dragonwell下载页](https://github.com/alibaba/dragonwell8/wiki/%E4%B8%8B%E8%BD%BD%E9%95%9C%E5%83%8F(Mirrors-for-download)) 

# Release信息
[标准版Release Notes](https://github.com/alibaba/dragonwell8/wiki/%E9%98%BF%E9%87%8C%E5%B7%B4%E5%B7%B4Dragonwell8-Standard%E5%8F%91%E5%B8%83%E8%AF%B4%E6%98%8E) and 
[标准版Release NotesRelease Notes](https://github.com/alibaba/dragonwell8/wiki/%E9%98%BF%E9%87%8C%E5%B7%B4%E5%B7%B4Dragonwell8-Extended%E5%8F%91%E5%B8%83%E8%AF%B4%E6%98%8E).

