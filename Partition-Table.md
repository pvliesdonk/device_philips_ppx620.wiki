# Partition Table
The MMC contains a GPT partition table.

### Partition table
In version 1.0.25. Please check before overwriting any partition. 
```
# gdisk -l full.img
```

|Number | Name        | Start sector  (hex)      | End sector | # sectors (hex)         | Size       | 
|-------|-------------|--------------------------|------------|-------------------------|------------|
| 1 | uboot           | 16.384 (0x00004000))     |     24.575 |      8.192 (0x00002000) | 4.0 MiB    |
| 2 | trust           | 24.576 (0x00006000)      |     32.767 |      8.192 (0x00002000)  | 4.0 MiB    |
| 3 | misc            | 32.768 (0x00008000)      |     40.959 |      8.192 (0x00002000)  | 4.0 MiB    |
| 4 | baseparameter   | 40.960 (0x0000A000)      |     43.007 |      2.048 (0x00000800)  | 1024.0 KiB |
| 5 | resource        | 43.008  (0x0000A800)     |     75.775 |     32.768 (0x00008000)  | 16.0 MiB   |
| 6 | kernel          | 75.776  (0x00012800)     |    141.311 |     65.536 (0x00010000)  | 32.0 MiB   |
| 7 | dtb             | 141.312 (0x00022800)     |    149.503 |      8.192 (0x00002000)  | 4.0 MiB    |
| 8 | dtbo            | 149.504 (0x00024800)     |    157.695 |      8.192 (0x00002000)  | 4.0 MiB    |
| 9 | logo            | 157.696 (0x00026800)     |    190.463 |     32.768 (0x00008000)  | 16.0 MiB   |
|10 | vbmeta          | 190.464 (0x0002E800)     |    192.511 |      2.048 (0x00000800)  | 1024.0 KiB |
|11 | boot            | 192.512 (0x0002F000)     |    258.047 |     65.536 (0x00010000)  | 32.0 MiB   |
|12 | recovery        | 258.048 (0x0003F000)     |    389.119 |    131.072 (0x00020000)  | 64.0 MiB   |
|13 | backup          | 389.120 (0x0005F000)     |    421.887 |     32.768 (0x00008000)  | 16.0 MiB   |
|14 | cache           | 421.888 (0x00067000)     |    946.175 |    524.288 (0x00080000)  | 256.0 MiB  |
|15 | system          | 946.176 (0x000E7000)     |  5.140.479 |  4.194.304 (0x00400000)  | 2.0 GiB    |
|16 | metadata        | 5.140.480 (0x004E7000)   |  5.173.247 |     32.768 (0x00008000)  | 16.0 MiB   |
|17 | vendor          | 5.173.248 (0x004EF000)   |  5.566.463 |    393.216 (0x00060000)  | 192.0 MiB  |
|18 | oem             | 5.566.464 (0x0054F000)   |  6.615.039 |  1.048.576 (0x00100000)  | 512.0 MiB  |
|19 | frp             | 6.615.040 (0x0064F000)   |  6.616.063 |      1.024 (0x00000400)  | 512.0 KiB  |
|20 | security        | 6.616.064 (0x0064F400)   |  6.620.159 |      4.096 (0x00001000)  | 2.0 MiB    |
|21 | picosetting     | 6.620.160 (0x00650400)   |  6.628.351 |      8.192 (0x00002000)  | 4.0 MiB    |
|22 | userdata        | 6.628.352 (0x00652400)   | 30.535.646 | 23.907.295 (0x0016CBDF)  | 11.4 GiB   |	

### Short descriptions

|# | name          | description | 
|--|---------------|-----|
| 1| uboot         | Contains the u-boot bootloader |
| 2| trust         | Relates to trusted firmware |
| 3| misc          | *"Tiny partition used by recovery to stash some information away about what it is doing in case the device is restarted while the OTA package is being applied."*[^1] |
| 4| baseparameter | ??? |
| 5| resource      | ??? |
| 6| kernel        | Expected to contain a Linux kernel, but apparently not in use. |
| 7| dtb           | Expected to contain a flattened device tree, but apparently not in use. | 
| 8| dtbo          | Expected to contain devicetree overlays, but apparently not in use. |
| 9| logo          | Expected to contain a bootup logo, but apparently not in use |
|10| vbmeta        | Part of Android Verified Boot (AVB)[^2] |
|  |               | "*The central data structure used in AVB is the VBMeta struct. This data structure contains a number of descriptors (and other metadata) and all of this data is cryptographically signed. Descriptors are used for image hashes, image hashtree metadata, and so-called chained partitions."*[^3] | 
|  |               | AVB is not in use |
|11| boot          | *"Contains the Linux kernel and a minimal root filesystem (loaded into a RAM disk). It mounts system and other partitions and starts the runtime located on the system partition."*[^1]| 
|  |               | Confirmed to hold an android bootimg without ramdisk. Boots directly into system partition | 
|12| recovery      | *"Contains a second complete Linux system, including a kernel and the special recovery binary that reads a package and uses its contents to update the other partitions."*[^1]|
|  |               | Confirmed to hold an android bootimg with ramdisk. | 
|13| backup        | ??? |
|14| cache         | *"Temporary holding area used by a few applications (accessing this partition requires special app permissions) and for storage of downloaded OTA update packages. Other programs use this space with the expectation that files can disappear at any time. Some OTA package installations may result in this partition being wiped completely. The cache also contains the update logs from an OTA update."*[^1]|
|15| system        | Contains system applications and libraries that have source code available on Android Open Source Project (AOSP). During normal operation, this partition is mounted read-only; its contents change only during an OTA update. [^1]|
|  |               | Contains an ext4 partition image |
|16| metadata      | ??? |
|17| vendor        | *"Contains system applications and libraries that do not have source code available on Android Open Source Project (AOSP). During normal operation, this partition is mounted read-only; its contents change only during an OTA update."*[^1] |
|  |               | Contains an ext4 partition image | 
|18| oem           | ext4 oem partition. Contains additional APKs such as the Smart Youtube and the patched Netflix. |
|19| frp           | ??? |
|20| security      | ??? |
|21| picosetting   | ??? |
|22| userdata      | *"Stores the data saved by applications installed by the user, etc. This partition is not normally touched by the OTA update process."*[^1] |  
|  |               | Contains a F2FS partition images |

[^1]: [AOSP Non-A/B System Updates](https://source.android.com/devices/tech/ota/nonab/index.html)
[^2]: [AOSP Android Verified Boot](https://source.android.com/security/verifiedboot/avb)
[^3]: [Android Verified Boot 2.0](https://android.googlesource.com/platform/external/avb/+/master/README.md)
