## MMC analysis

### Flash Information
In RockUSB mode
```
# rkdeveloptool rfi
Flash Info:
	Manufacturer: SAMSUNG, value=00
	Flash Size: 7393 MB
	Block Size: 512 KB
	Page Size: 2 KB
	ECC Bits: 0
	Access Time: 40
	Flash CS: Flash
	Access Time: 40
	Flash CS: Flash
```

### Dumping the whole MMC
The MMC has a size of 7393 MiB, which equals (7.393\*2.048)=30.535.680 sectors.
Here we will dump them all using rkdeveloptool with RockUsb mode:
```
# rkdeveloptool rl 0 30535680 full.img
```

### Flashing the whole MMC
Did not actually test this
```
# rkdeveloptool wl 0 full.img
```

### Dumping one partition
Look up start sector and partition length (# sectors) in the table below. Dump with:
```
# rkdeveloptool rl <start> <length> partition.img
```

### Flashing one partition
Look up start sector in the table below. Flasg with:
```
# rkdeveloptool wl <start> partition.img
```
TODO: rkdeveloptool also has a wlx that should write directly to a named partition. Did not try this yet, as other tools did not interpret the partition table correctly.
