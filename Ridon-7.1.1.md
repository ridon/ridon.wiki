# Install SDK
If you haven’t previously installed adb and fastboot, you can [download from Google](https://dl.google.com/android/repository/platform-tools-latest-linux.zip). Extract it using: unzip platform-tools-latest-linux.zip -d ~

Now we have to add adb and fastboot to our path. Open ~/.bashrc and add the following:
```
# add Android SDK platform tools to path
if [ -d "$HOME/platform-tools" ] ; then
    PATH="$HOME/platform-tools:$PATH"
fi
```

# Install the build packages
You'll need:
```
bc bison build-essential curl flex g++-multilib gcc-multilib git gnupg gperf imagemagick lib32ncurses5-dev lib32readline-gplv2-dev lib32z1-dev libesd0-dev liblz4-tool libncurses5-dev libsdl1.2-dev libwxgtk2.8-dev libxml2 libxml2-utils lzop openssl-dev pngcrush rsync schedtool squashfs-tools xsltproc zip zlib1g-dev
```
For Ubuntu 15.10 (wily) and newer, substitute: lib32readline-gplv2-dev → lib32readline6-dev

For Ubuntu 16.04 (xenial) and newer, substitute: libwxgtk2.8-dev → libwxgtk3.0-dev


# Setup:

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

Then you can build for the devices listed in the menu shown on the top right of this page.

