# Keep recovery on boot

PPX620 recovers its original recovery on booting the system. 

It does this by executing the script `/system/bin/install-recovery.sh`, which rewrites the recovery partition with stock recovery (recreated from the boot image).

To disable this behaviour, install `1_update-protectrecovery.zip` attached to [releases v1.0](https://github.com/pvliesdonk/device_philips_ppx620/releases/tag/v1.0) via TWRP.
This zip-file includes a script that simply renames `/system/bin/install-recovery.sh`.