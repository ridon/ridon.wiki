## Debian Based System ##
* Use 64 bit system
* Add 32 bit architecture
```
sudo dpkg --add-architecture i386
sudo apt-get update
```

* Installing dependencies
```
sudo aptitude install  bison flex git-core gperf libncurses-dev build-essential squashfs-tools openjdk-7-jre openjdk-7-jdk pngcrush wget zip zlib1g-dev lzma libxml2-utils libc6-dev-i386 g++-multilib lib32z1-dev lib32readline-gplv2-dev lib32ncurses5-dev zlib1g-dev:i386
```