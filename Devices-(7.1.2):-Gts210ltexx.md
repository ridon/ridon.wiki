# Samsung Tab SM-T815  (gts210ltexx)

## Setup
Please follow setup instructions described in 
[this page](https://github.com/ridon/ridon/wiki/Ridon-7.1.2)

## Build
```
source build/envsetup.sh
breakfast gts210ltexx
export USE_CCACHE=1
prebuilts/misc/linux-x86/ccache/ccache -M 50G
export ANDROID_JACK_VM_ARGS="-Dfile.encoding=UTF-8 -XX:+TieredCompilation -Xmx4G"
croot
brunch gts210ltexx
```

## Result
You will have a zip file in `out/target/product/gts210ltexx/` directory which you can transfer into an Bacon device and use recovery tool to flash it.

##
