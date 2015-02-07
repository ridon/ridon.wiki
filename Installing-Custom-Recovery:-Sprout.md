# Installing Tools
```
sudo aptitude install android-tools-adb android-tools-fastboot
```

# Entering Fastboot Mode
* enable USB Debungging
* reboot into bootloader
```
adb reboot bootloader
```

# Unlock Bootloader
```
fastboot oem unlock
fastboot format userdata
```

# Installing Custom Recovery
* Download [ClockWorkMod v6.0.5.1](https://www.androidfilehost.com/?fid=23681161096069936) or [TWRP v2.8](https://www.androidfilehost.com/?fid=23681161096070313) or [PhilZ Touch v6.57.9](https://www.androidfilehost.com/?fid=23681161096069959)
* Flash it
```
fastboot flash recovery recovery.img
fastboot reboot
```