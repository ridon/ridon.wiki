1. Add the build system, and the wanted sources to your manifest.

Find your manifest file `(check inside ${ANDROID_BUILD_TOP}/.repo/manifests/)` and add the following to `default.xml`:
```
<remote name="opengapps" fetch="https://github.com/opengapps/"  />

<project path="vendor/opengapps/build" name="aosp_build" revision="master" remote="opengapps" />
<project path="vendor/opengapps/sources/all" name="all" clone-depth="1" revision="master" remote="opengapps" />

<!-- arm64 depends on arm -->
<project path="vendor/opengapps/sources/arm" name="arm" clone-depth="1" revision="master" remote="opengapps" />
<project path="vendor/opengapps/sources/arm64" name="arm64" clone-depth="1" revision="master" remote="opengapps" />
```


2. Set the desired OpenGapps variant

In your `device/manufacturer/device-name/device.mk` file, in the beginning, add:
```
GAPPS_VARIANT := pico
```

3. Include the opengapps-packages.mk file

The opengapps-packages.mk file will make the Android build system build the necessary `PRODUCT_PACKAGES`, and include the necessary `PRODUCT_COPY_FILES`.

In `device/manufacturer/device-name/device.mk` file, towards the end, add end of file:

```
$(call inherit-product, vendor/opengapps/build/opengapps-packages.mk)
```

4. Disable stock packages overrides

You can tell the GApps packages not to override the stock packages. This can be defined inside `device/manufacturer/device-name/device.mk` by adding the GApps package to `GAPPS_BYPASS_PACKAGE_OVERRIDES`. Example bypass `SetupWizard`:

```
GAPPS_BYPASS_PACKAGE_OVERRIDES := SetupWizard
```