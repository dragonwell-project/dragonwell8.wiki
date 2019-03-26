# Repositories
Source code of Alibaba Dragonwell8 was derived from the [OpenJDK 8u](http://hg.openjdk.java.net/jdk8u/jdk8u/) forest. So just like the OpenJDK 8u forest, there are multiple git repositories in Alibaba Dragonwell8's code base.

- [dragonwell8](https://github.com/alibaba/dragonwell8)
 \- [dragonwell8_hotspot](https://github.com/alibaba/dragonwell8_hostpot)
 |- [dragonwell8_jdk](https://github.com/alibaba/dragonwell8_jdk)
 |- [dragonwell8_langtools](https://github.com/alibaba/dragonwell8_langtools)
 |- [dragonwell8_jaxp](https://github.com/alibaba/dragonwell8_jaxp)
 |- [dragonwell8_jaxws](https://github.com/alibaba/dragonwell8_jaxws)
 |- [dragonwell8_nashorn](https://github.com/alibaba/dragonwell8_nashorn)
 \- [dragonwell8_corba](https://github.com/alibaba/dragonwell8_corba)

The repository where you are reading this Wiki is the top repository of the code base, it meant to be the starting point of new developers.

To get all the source code, just
```
git clone git@github.com:alibaba/dragonwell8.git
cd dragonwell8
bash get_source_dragonwell.sh -s github
```

# Issues and pull requests
Issues/PullRequests are enabled on repository basis, which means if you wanna file a bug or contribute a patch to HotSpot module, you have to goto the [dragonwell8_hotspot](git@github.com:alibaba/dragonwell8_hotspot.git) sub-repo to operate.

