# Signing Ridon builds
## Preparing the keys and certificates
Prepare all  keys and certificates needed to sign the apks as well as the image builds. These keys are stored in `~/.ridon-certs`. This is done in the builder machine. 

```
$ mkdir ~/.ridon-certs
$ export subject='/C=ID/ST=Jawa Barat/L=Bojong Baru/O=Ridon/OU=Ridon Builders/CN=build.ridon.id/emailAddress=builder@ridon.id'
$ croot
$ for x in releasekey ridon otakey cyngn-app cyngn-priv-app platform shared media testkey; do ./development/tools/make_key ~/.ridon-certs/$x "$subject";done
```

When you're asked for the password the first time (which is the `releasekey`), enter it. For the next keys you can optionally left them without password. For releasing trusted images, the certificates above should be issued by CA.

Then check out key configuration repo:
```
$ croot
$ git clone https://github.com/ridon/ridon_keys.git vendor/cm-priv
```

## Signing release images

The building is supposed to be done manually because of the use of the password.

```
# ... then breakfast...but not brunch
$ croot
$ sed -i 's/BUILD_KEYS := dev-keys/BUILD_KEYS := release-keys/' build/core/Makefile
$ mka BUILD_NUMBER=2017092101 target-files-package dist
$ export MODVERSION=`grep -r ro.modversion $OUT/system/build.prop | cut -f2 -d=`
$ export BUILD_NUMBER=2017092101
$ ./build/tools/releasetools/sign_target_files_apks -o -d ~/.ridon-certs out/dist/*-target_files-$BUILD_NUMBER.zip signed-target_files-$BUILD_NUMBER.zip
$ ./build/tools/releasetools/ota_from_target_files -k ~/.ridon-certs/otakey --block --backup=true signed-target_files-$BUILD_NUMBER.zip $OUT/ridon-$MODVERSION-signed-$BUILD_NUMBER.zip
$ ls -l $OUT/*signed-*.zip
```
The output is the `ridon-$MODVERSION-signed-$BUILD_NUMBER.zip` file in the `$OUT` directory. 

### Using full ota for updates
[OTA Updates](https://github.com/ridon/ridon/wiki/Releasing-OTA-images)
```
$ mkdir ~/ridon/ROM/device-name/updates
$ cp $OUT/ridon-$MODVERSION-signed-$BUILD_NUMBER.zip ~/ridon/ROM/device-name/updates/
```
 
Note: 
* For ota update, please use variant `user` in breakfast command
* `BUILD_NUMBER=2017092101`, use fulldate+number