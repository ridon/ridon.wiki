# Google Android One (Sprout)

* Site:  http://www.android.com/one/

## Setup
Please follow setup instructions described in 
[this page](https://github.com/ridon/ridon/wiki/Ridon-5.0)

## Device repository setup
Get [this ridon-device.xml](https://raw.githubusercontent.com/ridon/ridon-device-google-sprout/ridon-5.0/ridon-device.xml)

```
cd $RIDON/ridon-5.0
mkdir -p .repo/local_manifests
wget -O .repo/local_manifests/ridon-device.xml https://raw.githubusercontent.com/ridon/ridon-device-google-sprout/ridon-5.0/ridon-device.xml
../tools/repo sync

```

## Build
```
. build/envsetup.sh
lunch ridon-sprout_userdebug
make -j9 otapackage
```

## Result
You will have a zip file in `$RIDON/ridon-5.0/out/target/product/sprout/` directory which you can transfer into a Sprout device and use recovery tool to flash it.

##
