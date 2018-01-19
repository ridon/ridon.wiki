# Google Android One (First Generation: Sprout4)

* Site:  http://www.android.com/one/

## Setup
Please follow setup instructions described in 
[this page](https://github.com/ridon/ridon/wiki/Ridon-7.1.2)

## Device repository setup
Get [this device-sprout.xml](https://raw.githubusercontent.com/ridon/local_manifests/ridon-7.1.2/device_sprout4.xml)

```
mkdir -p .repo/local_manifests

wget -O .repo/local_manifests/roomservice.xml https://raw.githubusercontent.com/ridon/local_manifests/ridon-7.1.2/device_sprout4.xml
repo sync
```

## Build

```
source build/envsetup.sh
breakfast sprout4
export USE_CCACHE=1
prebuilts/misc/linux-x86/ccache/ccache -M 50G
export ANDROID_JACK_VM_ARGS="-Dfile.encoding=UTF-8 -XX:+TieredCompilation -Xmx4G"
croot
brunch sprout4
```

## Result
You will have a zip file in `out/target/product/sprout4/` directory which you can transfer into an Sprout device and use recovery tool to flash it.

## Custom Recovery
Install [Custom Recovery](https://github.com/ridon/ridon/wiki/Installing-Custom-Recovery:-Sprout)

