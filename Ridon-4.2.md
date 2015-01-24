# Quick start:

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
mkdir ridon-4.2
cd ridon-4.2
../tools/repo init --depth 1 -u git://github.com/ridon/ridon.git -b ridon-4.2
```

## Sync source code
```
cd $RIDON
cd ridon-4.2
$RIDON/tools/repo sync
vendor/ridon/get-prebuilts
prebuilts/misc/linux-x86/ccache/ccache -M 50G
```

## Build
```
export ANDROID_JAVA_HOME=$JAVA_HOME
export CCACHE=1
cd $RIDON/ridon-4.2
. build/envsetup.sh
lunch
make bacon
```