# Maguro

## Setup
Please follow setup instructions described in 
[this page](https://github.com/ridon/ridon/wiki/Ridon-5.0)

## Device repository setup
Get [this ridon-device.xml](https://raw.githubusercontent.com/ridon/ridon-device-samsung-maguro/ridon-5.0/ridon-device.xml)

```
cd $RIDON

```

## Build
```
lunch ridon-maguro_userdebug
make -j9 otapackage
```

