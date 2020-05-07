# Rooted ADB access

By default any android device will give restricted access via the ADB interface.
It is possible to increase this access to root access by 
1. set the following flags in `/system/etc/prop.default`
   - `ro.secure=0`
   - `ro.adb.secure=0`
   - `ro.debuggable=1`
2. replace `/system/bin/adbd` with an insecure version.

This insecure version of `adbd` is built as part of TWRP and available as `/sbin/adbd` while running the custom recovery.

Alternatively, install `2_update-root.zip` attached to [releases v1.0](https://github.com/pvliesdonk/device_philips_ppx620/releases/tag/v1.0) via TWRP will give you root access through ADB (both cable and/or network). Afterwards you can use ADB to make direct modifications to the system partition.