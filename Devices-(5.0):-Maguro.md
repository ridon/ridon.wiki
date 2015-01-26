# Samsung Galaxy Nexus (Maguro)

* Site: http://www.samsung.com/us/mobile/cell-phones/SPH-L700ZKASPR

## Setup
Please follow setup instructions described in 
[this page](https://github.com/ridon/ridon/wiki/Ridon-5.0)

## Device repository setup
Get [this ridon-device.xml](https://raw.githubusercontent.com/ridon/ridon-device-samsung-maguro/ridon-5.0/ridon-device.xml)

```
cd $RIDON/ridon-5.0
mkdir -p .repo/local_manifests
wget -O .repo/local_manifests/ridon-device.xml https://raw.githubusercontent.com/ridon/ridon-device-samsung-maguro/ridon-5.0/ridon-device.xml
../tools/repo sync

```

## Build
```
. build/envsetup.sh
lunch ridon-maguro_userdebug
cp build/core/root.mk Makefile 
make -j9 otapackage
```

## Result
You will have a zip file in `$RIDON/ridon-5.0/out/target/product/maguro/` directory which you can transfer into a Maguro device and use recovery tool to flash it.


