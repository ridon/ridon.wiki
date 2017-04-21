# OnePlus One (Bacon)

* Site:  https://oneplus.net/one

## Setup
Please follow setup instructions described in 
[this page](https://github.com/ridon/ridon/wiki/Ridon-7.1.2)

## Device repository setup
Get [this device-bacon.xml](https://raw.githubusercontent.com/ridon/local_manifests/ridon-7.1.2/device_bacon.xml)

```
mkdir -p .repo/local_manifests

wget -O .repo/local_manifests/roomservice.xml https://raw.githubusercontent.com/ridon/local_manifests/ridon-7.1.2/device_bacon.xml
repo sync
```

## Build

```
source build/envsetup.sh
breakfast bacon
export USE_CCACHE=1
prebuilts/misc/linux-x86/ccache/ccache -M 50G
export ANDROID_JACK_VM_ARGS="-Dfile.encoding=UTF-8 -XX:+TieredCompilation -Xmx4G"
croot
brunch bacon
```

## Result
You will have a zip file in `out/target/product/bacon/` directory which you can transfer into an Bacon device and use recovery tool to flash it.

##
