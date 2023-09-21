# Repositories

xx: [https://github.com/actions/setup-java](https://github.com/actions/setup-java)

# Usage

[Alibaba Dragonwell Usage](https://github.com/actions/setup-java/blob/main/docs/advanced-usage.md#alibaba-dragonwell)

**NOTE:** Alibaba Dragonwell only provides jdk.

## java-version is defined as major version
Then the latest version of dragonwell of the major version will be obtained.
```
steps:
- uses: actions/checkout@v3
- uses: actions/setup-java@v3
  with:
    distribution: 'dragonwell'
    java-version: '8'
- run: java -version
```
The result of the above code
![image](https://dragonwell.oss-cn-shanghai.aliyuncs.com/images/actions-dw8-1.jpg)
##java-version is defined as a specific version number
Then the corresponding version of dragonwell will be obtained.
```
steps:
- uses: actions/checkout@v3
- uses: actions/setup-java@v3
  with:
    distribution: 'dragonwell'
    java-version: '8.13.14'
- run: java -version
```
The result of the above code
![image](https://dragonwell.oss-cn-shanghai.aliyuncs.com/images/actions-dw8-2.jpg)
