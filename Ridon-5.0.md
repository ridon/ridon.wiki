# Quick start:

Below are steps to get the emulator images for Ridon 5.0.

## Initialize work directory

```
mkdir ridon
cd ridon
export RIDON=$(pwd)
```

## Get repo tool

```
cd $RIDON
mkdir tools
cd tools
wget http://commondatastorage.googleapis.com/git-repo-downloads/repo
chmod a+x repo
cd $RIDON
```

## Setup source code
```
cd $RIDON
mkdir ridon-5.0
cd ridon-5.0
../tools/repo init --depth 1 -u git://github.com/ridon/ridon.git -b ridon-5.0
```

## Sync source code
```
cd $RIDON
cd ridon-5.0
$RIDON/tools/repo sync
vendor/ridon/get-prebuilts
prebuilts/misc/linux-x86/ccache/ccache -M 50G
```

## Build preparation
```
export ANDROID_JAVA_HOME=$JAVA_HOME
export CCACHE=1
cd $RIDON/ridon-5.0
. build/envsetup.sh
```

## Build Ridon 5.0 emulator
```

lunch ridon_emulator_x86-userdebug
cp build/core/root.mk Makefile 
make 
```

## Result

We will get `system.img`, `kernel`, `ramdisk.img`. Then we can load them using Android emulator.