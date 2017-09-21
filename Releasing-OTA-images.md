This is the steps to prepare OTA images before an automatic mean can be developed. The update images are prepared for a certain build `BUILD_NUMBER`.

# Steps
1. Release a base image
2. Produce OTA diff images

# Producing OTA images
1. Create a new update image using the same procedure as when you're signing a build.
2. Create an OTA update image:
`./build/tools/releasetools/ota_from_target_files -i OLD-signed-target-files.zip new-signed-target-files.zip incremental_ota_update.zip `

* `OLD-signed-target-files.zip` is the `signed-target-files.zip` from the previous version.
* `new-signed-target-files.zip` is the new signed build (not the image)
* `incremental_ota_update.zip` is the OTA image
* Incremental OTA update error on recovery *(conflict release-keys with dev-keys)*, please use full OTA image from [Signing Build](https://github.com/ridon/ridon/wiki/Signing-builds#signing-release-images)

### Example
If we have one build, for example `fb5252de04`. Then we published it. Then if we have an update to that build, we will publish this under `fb5252de04` directory (see below). If we have another update, we will publish it again under this directory. If this update is for example `1244352332fe`, and we have another update for `1244352332fe`. Then we publish this under `1244352332fe` and not under `fb5252de04`.

## Publishing a image

```
$ croot
# ... build your product
$ export $BUILD=bacon                 # Product 
$ export $BUILD_TYPE=unofficial       # unofficial, nightly, release, etc
$ export BUILD_NUMBER=`cat out/build_number.txt` # the build number, eg fb5252de04, 20170807, etc
$ mkdir -p ~/ridon/ROM/api/v1/$CM_BUILD/$BUILD_TYPE/$BUILD_NUMBER
$ pushd ~/ridon/ROM/api/v1/$CM_BUILD/$BUILD_TYPE/$BUILD_NUMBER
# ... edit update.json
$ pod
```

## updates.json

Edit `updates.json` file with information as described below.

### ID
```
$ ID32=`uuid|tr -d "-"`
$ ID=${ID32:0:24}
```

### Prepare data
* `datetime` is the output of `cat out/build_date.txt`, there is no quotes, only the number
* `filename` is the image zip file name (only the file name without path). Must have the quotes. This is the ~~`incremental_ota_update.zip`~~ `ridon-$MODVERSION-signed-$BUILD_NUMBER.zip` that we talked about in previous section.
* `ID` is the ID as captured above. Must have quotes
* `BUILD_TYPE` is the build type: `unofficial`, `nightly`, etc
* `URL` is the full URL of the image
* `VERSION` is the version of the original image version. `grep -r ro.cm.build.version= out/target/product/bacon/system`


This is the format of `updates.json`
```
{
  "response": [
    {
      "datetime": DATE, 
      "filename": "FILENAME", 
      "id": "ID", 
      "romtype": "BUILD_TYPE", 
      "url": "URL", 
      "version": "VERSION"
    }
  ]
}
```
