# 概述

Alibaba Dragonwell 8 AI 增强版（AI-Extension）是基于 Dragonwell 8 Extended Edition 开发的 OpenJDK 生产级下游发行版。AI 增强版专为 AI 大数据场景深度优化，通过 Native 加速技术，帮助企业客户最大化 Java 应用在 AI 大数据场景下的性能表现。

# 安装与集成

Dragonwell AI-Extension 是 Alibaba Dragonwell JDK 的扩展，本身基于 Dragonwell 8.28.27 或更新的版本。您可使用以下命令安装最新的 AI-Extension 包：

```shell
yum install java-8-alibaba-dragonwell-ai-extension
```

# 使用指南

AI-Extension 支持两个参数：

- `-XX:+UseAIExtension`：这个参数用来启用 AI-Extension 能力，目前还是预览功能，需要配合 `-XX:+UnlockExperimentalVMOptions` 选项使用。随着系统的成熟，该选项将在后续版本中转为正式功能。
- `-XX:AIExtensionUnit=xxx`：这个参数可以用来加载针对不同场景设计的特定的加速库。

AI-Extension 目前支持在 x86-64 平台加速 Spark 3.5.x。如需开启该特性，可在 Java 启动命令中添加以下参数：

```shell
java -XX:+UnlockExperimentalVMOptions -XX:+UseAIExtension -XX:AIExtensionUnit=spark_3.5 ..
```

# 兼容性与支持

Alibaba Dragonwell 8 AI 增强版基于 Dragonwell 8 Extended Edition 开发。Dragonwell 8 Extended Edition 为 OpenJDK 8 下游，您可直接使用 AI 增强版运行现有的 JDK 8 应用，无需进行任何代码适配或迁移。

Alibaba Dragonwell 8 AI 增强版提供长期支持（LTS），维护周期和 OpenJDK 保持同步：我们将在每个季度发布更新版本。在此期间阿里云将持续为 Dragonwell 8 提供性能优化和安全性维护服务，您可放心使用。