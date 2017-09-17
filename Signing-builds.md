# Signing Ridon builds
## Preparing the keys and certificates
Prepare all  keys and certificates needed to sign the apks as well as the image builds. These keys are stored in `~/.ridon-certs`. This is done in the builder machine. 

```
$ mkdir ~/.ridon-certs
$ export subject='/C=ID/ST=Jawa Barat/L=Bojong Baru/O=Ridon/OU=Ridon Builders/CN=build.ridon.id/emailAddress=builder@ridon.id'
$ croot
$ for x in releasekey platform shared media; do ./development/tools/make_key ~/.ridon-certs/$x "$subject";done
```

When you're asked for the password the first time (which is the `releasekey`), enter it. For the next keys you can optionally left them without password. For releasing trusted images, the certificates above should be issued by CA.

Then check out key configuration repo:
```
$ croot
$ git clone git@github.com:ridon/ridon_keys.git
```

## Signing release images

The building is supposed to be done manually because of the use of the password.

```
$ export PRODUCT_DEFAULT_DEV_CERTIFICATE=~/.ridon-certs/
# ... then breakfast...but not brunch
$ croot
$ mka target-files-package dist
$ export MODVERSION=`grep -r ro.modversion $OUT/system/build.prop | cut -f2 -d=`
$ ./build/tools/releasetools/sign_target_files_apks -o -d ~/.ridon-certs out/dist/*-target_files-*.zip signed-target_files.zip
$ ./build/tools/releasetools/ota_from_target_files -k ~/.ridon-certs/releasekey --block --backup=true signed-target_files.zip $OUT/ridon-$MODVERSION-signed.zip
$ ls -l $OUT/*signed.zip
```
The output is the `ridon-$MODVERSION-signed.zip` file in the `$OUT` directory. 