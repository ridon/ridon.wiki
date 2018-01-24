# Xiaomi Redmi Note 4G (Dior)

* Site: http://www.mi.com/en/note4g/

## Setup
Please follow setup instructions described in 
[this page](https://github.com/ridon/ridon/wiki/Ridon-7.1.2)

## Device repository setup
Get [this device-dior.xml](https://raw.githubusercontent.com/samsulmaarif/local_manifests/ridon-7.1.2/device_dior.xml)

```
mkdir -p .repo/local_manifests

wget -O .repo/local_manifests/roomservice.xml https://raw.githubusercontent.com/ridon/local_manifests/ridon-7.1.2/device_dior.xml
repo sync
```

## Build
```
source build/envsetup.sh
breakfast dior
export USE_CCACHE=1
prebuilts/misc/linux-x86/ccache/ccache -M 50G
export ANDROID_JACK_VM_ARGS="-Dfile.encoding=UTF-8 -XX:+TieredCompilation -Xmx4G"
croot
brunch dior
```

## Result
You will have a zip file in `out/target/product/dior/` directory which you can transfer into an Ferrari device and use recovery tool to flash it.

##
