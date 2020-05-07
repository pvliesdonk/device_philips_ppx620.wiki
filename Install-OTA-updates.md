### OTA updates
Over-the-air updates stop working with a custom recovery. You cannot install the Philips OTA update zip via TWRP recovery, since it will do some sanity checking before proceeding with the update.

You can manually download the OTA update [here](http://rk-ota.picopix.com/OtaUpdater/android?product=PPX620&version=1.0.21) and modify the downloaded update.zip file by removing the version compatibility check: 
Inside the update.zip:
- remove the file compatibility.zip 
- remove the first two lines of the script file META-INF/com/google/android/updater-script.

Alternatively, you can use TWRP to flash the pre-modified file `update_x.y.zz_nocompat.zip` from the [releases page](https://github.com/pvliesdonk/device_philips_ppx620/releases) which has these patches already in place. This will bring you system back to stock x.y.zz. A factory reset may be necessary if you heavily modified your system. 

I will try to keep a patched zip of the most revent OTA in this location.