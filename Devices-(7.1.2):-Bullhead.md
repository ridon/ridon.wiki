# LG Nexus 5X (Bullhead)

Sites: https://www.google.com/nexus/5x

## Setup
Please follow setup instructions described in 
[this page](https://github.com/ridon/ridon/wiki/Ridon-7.1.2)

## Device repository setup
Get [this [device-bullhead.xml](https://raw.githubusercontent.com/ridon/local_manifests/ridon-7.1.2/device_bullhead.xml)

```
mkdir -p .repo/local_manifests

wget -O .repo/local_manifests/roomservice.xml https://raw.githubusercontent.com/ridon/local_manifests/ridon-7.1.2/device_bullhead.xml
repo sync
```

## Build
```
source build/envsetup.sh
breakfast bullhead
export USE_CCACHE=1
prebuilts/misc/linux-x86/ccache/ccache -M 50G
export ANDROID_JACK_VM_ARGS="-Dfile.encoding=UTF-8 -XX:+TieredCompilation -Xmx4G"
croot
brunch bullhead
```

## Result
You will have a zip file in `out/target/product/bullhead/` directory which you can transfer into an Bullhead device and use recovery tool to flash it.

##