# USB Debugging

Requirements:
- Use an USB-A to USB-A cable. 
- You need different drivers for the various modes described below.
  - ADB USB Driver. RockChip specific drivers (with precoded VID/PID) are in [here](https://github.com/rockchip-linux/tools/raw/master/windows/DriverAssitant_v4.91.zip), but the reference Google drivers [here] 
  - Android platform tool (ADB/Fastboot). Grab [here](https://developer.android.com/studio/releases/platform-tools)
  
*note:* Fastboot and Rockusb mode don't give any visual feedback, but can be distinguished via the USB device id on the host device

### ADB Mode
via PPM launcher
1. Click ok 5 times in About > Software Version.
2. Then from the hidden android menu, go to Device Preferences > About and click 10 times on the build number. This is only needed once.
3. Finally go to Developer Options and enable both usb debugging and Internet Adb.
4. Plug in your USB-A to USB-A cable to your PC.
5. Enable USB Settings. This needs to be done after every reboot.
6. A new USB device will pop up on your PC with VID=0x2207 and PID=0x0006. Manually install the USB drivers for "Android ADB Interface".
7. Run `adb devices` at least once; the PPX620 will ask to authenticate the PC, which you should.

via Network
1. Click ok 5 times in About > Software Version.
2. Then from the hidden android menu, go to Device Preferences > About and click 10 times on the build number. This is only needed once.
3. Finally go to Developer Options and enable both usb debugging and Internet Adb.
4. Connect to the PPX620 via `adb connect <ip-address>:5555`


### Fastboot Mode
First, make sure you are connected via ADB. 

1. Run `adb reboot fastboot`
2. Disconnect USB-A cable if it was connected. PPX620 will not reboot when connected
3. PPX620 will reboot, screen will stay black
4. Connect USB-A to USB-A
5. A new USB device will pop up on your PC with VID=0x18D1 and PID=0xD00D. Manually install the USB drivers for "Android Bootloader Interface".
6. Verify you are connected with `fastboot devices`

*Note:* If you get a USB device with VID=0x2207, PID=0x320C, your device is not in Fastboot but in RockUSB mode, most likely because the USB-A cable was connected. Just hold the power button to power off and retry.

### RockUsb mode
Allows us to read/write directly to PPM flash. Highly dangerous, but useful :-D

See also [Rock-chips.com](http://opensource.rock-chips.com/wiki_Rockusb)

This mode essentially makes it impossible to brick the device, as long as Philips provides a factory image. There is also a related MaskRom mode, which is an even lower level method for flashing.

Entering:
- via adb
  - `adb reboot bootloader`
  - unplug then replug usb cable
- from poweroff
  - Turn PPM off.
  - insert pin into 'recover' pinhole (closes
  - Turn on PPM
  -  A new USB device will pop up on your PC with VID=0x18D1 and PID=0xD00D. Manually install the USB drivers for "Android Bootloader Interface".
  - release pin
  
Leaving:
- hold power button for a long time
    
*Note:* If you get a USB device with VID=0x2207, PID=0x320C, your device is not in RockUSB but in Fastboot  mode, most likely because the USB cable was disconnected. Just hold the power button to power off and retry.