# Samsung Galaxy S7 Edge (Hero2lte)

* Site:  http://www.samsung.com/id/smartphones/galaxy-s7-edge-g935/SM-G935FZBUXID/

## Setup
Please follow setup instructions described in 
[this page](https://github.com/ridon/ridon/wiki/Ridon-7.1.2)

## Device repository setup
Get [this device-hero2lte.xml](https://raw.githubusercontent.com/ridon/local_manifests/ridon-7.1.2/device_hero2lte.xml)

```
mkdir -p .repo/local_manifests

wget -O .repo/local_manifests/roomservice.xml https://raw.githubusercontent.com/ridon/local_manifests/ridon-7.1.2/device_hero2lte.xml
repo sync
```

## Build

```
source build/envsetup.sh
breakfast hero2lte
export USE_CCACHE=1
prebuilts/misc/linux-x86/ccache/ccache -M 50G
export ANDROID_JACK_VM_ARGS="-Dfile.encoding=UTF-8 -XX:+TieredCompilation -Xmx4G"
croot
brunch hero2lte
```

## Result
You will have a zip file in `out/target/product/hero2lte/` directory which you can transfer into an Hero2lte device and use recovery tool to flash it.

##
