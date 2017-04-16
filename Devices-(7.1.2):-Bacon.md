# OnePlus One (Bacon)

* Site:  https://oneplus.net/one

## Setup
Please follow setup instructions described in 
[this page](https://github.com/ridon/ridon/wiki/Ridon-7.1.1)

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
