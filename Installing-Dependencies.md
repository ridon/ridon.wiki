## Debian Based System ##
1. Use 64 bit system
1. Add 32 bit architecture
```
dpkg --add-architecture i386
apt-get update
```

1. Installing dependencies
```
apt-get install  bison flex git-core gperf libncurses-dev build-essential squashfs-tools openjdk-7-jre openjdk-7-jdk pngcrush wget zip zlib1g-dev lzma libxml2-utils libc6-dev-i386 g++-multilib lib32z1-dev lib32readline-gplv2-dev lib32ncurses5-dev zlib1g-dev:i386
```