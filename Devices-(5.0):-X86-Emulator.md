# X86 Emulator

## Setup
Please follow setup instructions described in 
[this page](https://github.com/ridon/ridon/wiki/Ridon-5.0)


## Build
```

lunch ridon_emulator_x86-userdebug
cp build/core/root.mk Makefile 
make 
```

## Result

We will get `system.img`, `kernel`, `ramdisk.img`. Then we can load them using Android emulator.