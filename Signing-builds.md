# Signing Ridon builds
## Preparing the test keys and certificates
Prepare all test keys and certificates needed to sign the apks as well as the image builds. These keys are stored in `~/.ridon-certs`. This is done in the builder machine. 

```
$ mkdir ~/.ridon-certs
$ export subject='/C=ID/ST=Jawa Barat/L=Bojong Baru/O=Ridon/OU=Ridon Builders/CN=build.ridon.id/emailAddress=builder@ridon.id'
$ for x in releasekey platform shared media verity; do ./development/tools/make_key ~/.ridon-certs/$x "$subject";done
```

For releasing trusted images, the certificates above should be issued by CA.

## Signing release images

Prior building images, let the build system knows where to look the keys:
```
export PRODUCT_VERITY_KEY=~/.ridon-certs/verity
export PRODUCT_DEFAULT_DEV_CERTIFICATE=~/.ridon-certs/
... then breakfast, brunch, fiesta...
```