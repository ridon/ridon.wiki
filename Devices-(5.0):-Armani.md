# Xiaomi RedMi 1s (Armani)

* Site:  http://www.mi.com/in/redmi1s/

## Setup
Please follow setup instructions described in 
[this page](https://github.com/ridon/ridon/wiki/Ridon-5.0)

## Device repository setup
Get [this ridon-device.xml](https://raw.githubusercontent.com/ridon/ridon-device-xiaomi-redmi1s/ridon-5.0/ridon-device.xml)

```
cd $RIDON/ridon-5.0
mkdir -p .repo/local_manifests
wget -O .repo/local_manifests/ridon-device.xml https://raw.githubusercontent.com/ridon/ridon-device-xiaomi-redmi1s/ridon-5.0/ridon-device.xml
../tools/repo sync

```

## Build
```
. build/envsetup.sh
lunch ridon-armani_userdebug
make -j9 otapackage
```

## Result
You will have a zip file in `$RIDON/ridon-5.0/out/target/product/armani/` directory which you can transfer into an Armani device and use recovery tool to flash it.

##
