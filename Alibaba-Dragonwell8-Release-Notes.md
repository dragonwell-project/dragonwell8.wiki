# Alibaba Dragonwell 8.0.0-b48
```
openjdk version "1.8.0_212"
OpenJDK Runtime Environment (Alibaba Dragonwell 8.0.0-b48) (build 1.8.0_212-b04)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell 8.0.0-b48) (build 25.212-b04, mixed mode)
```

## Bug fixes
- [Issue 33](https://github.com/alibaba/dragonwell8/issues/33) Synchronize with OpenJDK upstream 212u-b04
- [Issue 25](https://github.com/alibaba/dragonwell8/issues/25) Improve make.sh and add seperate version file.
- [Issue 5](https://github.com/alibaba/dragonwell8/issues/5) Fix failed test case TestThreadAllocationEvent.java in debug mode
- [Issue 6](https://github.com/alibaba/dragonwell8/issues/6) Add UnlockCommercialFeatures to improve compatibility for JFR
- [Issue 29](https://github.com/alibaba/dragonwell8/issues/29) Add Mozilla cacerts
- [Issue 30](https://github.com/alibaba/dragonwell8/issues/30) [Issue 34](https://github.com/alibaba/dragonwell8/issues/34) Update version
- [Issue 11](https://github.com/alibaba/dragonwell8/issues/11) Backport JDK-8217359: C2 compiler triggers SIGSEGV after transformation in ConvI2LNode::Ideal
- [Issue 13](https://github.com/alibaba/dragonwell8/issues/13) Backport JDK-8010500: [parfait] Possible null pointer dereference at hotspot/src/share/vm/opto/loopnode.hpp

# Alibaba Dragonwell 8.0-preview

```
openjdk version "1.8.0_202"
OpenJDK Runtime Environment (Dragonwell 8.0-preview) (build 1.8.0_202-b27)
OpenJDK 64-Bit Server VM (Dragonwell 8.0-preview) (build 25.202-b27, mixed mode)
```

## Features

### Garbage Collection
- Use CMS (-XX:+UseConcMarkSweep) as the default GC.

### Java Flight Recorder (JFR)
- Backported from OpenJDK11 to Dragowell 8.0.
- Added new command line option EnableJFR, which is off by default. You may specify -XX:+EnableJFR to use JFR.

### Serviceability
- Added new option mini to sub-command dump of jmap tool to skip content of primitive type arrays of heapdump. See jmap -help for more information.
- Added new option PrintYoungGenHistoAfterParNewGC to print the object histogram of young generation after a ParNew GC. It can be opened by jinfo.
- Added new option PrintGCRootsTraceTime to print the details of the ParNew GC like G1GC. It help users to find the problem of the long young gc pause time. It can be opened/closed by jinfo.
- Added new option ArrayAllocationWarningSize to print the calling stack of an array allocation whose size beyond the ArrayAllocationWarningSize , the default value of this option is 512M. It can be changed by jinfo.
### JWarmup
- Added new option CompilationWarmUpRecording to enable record mode of JWarmup. JVM will dump loaded class list and hot methods into "jwarmup profile". 
- Added new option CompilationWarmUp to enable warmup compilation mode of JWarmUp. JVM will load "jwarmup profile" at startup and do warmup compilation triggered by application request.
- Added new Java class com.alibaba.jwarmup.JWarmUp. It provides JAVA API to control JWarmUp behavior. Application can use this api to notify jvm to do warmup compilation, or check status, or ask JVM to deoptimize all warmup compiled methods.

## Bug fixes
- D13711 Fixed slow DNS reverse resolution bugs on low versions of Linux kernel.
- Fix incorrect metaspace usage in gc log after full GC
