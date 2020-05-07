# OpenGapps Google Apps TV
Get the OpenGapps tvstock zip from [here](https://opengapps.org/) (ARM64/9.0).
For all other versions, see [[OpenApps Google Apps]]

## Flashing zip file
Flash the downloaded zip file via TWRP.

## Feature modifications
In order to access TV apps we need to announce a couple of features to the system.
In `/system/etc/permissions/tv_core_hardware.xml` add/uncomment the following:

    <feature name="android.hardware.type.television" />
    <feature name="android.software.leanback" />
    <feature name="android.software.leanback_only" />
    <feature name="android.software.cts" />

## Setup wizard
First boot *will* hang on the Google Setup wizard, as it tries to connect to the ATV remote (which we don't have) and log in with an unregistered device (as we didn't register yet).

Two ways around:
1. dirty flash
  1. First flash the normal Gapps
  2. Pair airmote
  3. register device with Google, 
  4. dirty reflash stock rom (i.e. no wipe data, etc)
  5. dirty flash tv-gapps
2. Remove setupwraith, the setup wizard pplication
   
   This leaves the device unprovisioned, requiring the steps as outlined [here](https://github.com/a9rock64/device_google_atv/blob/master/TvProvision/src/com/android/tv/provision/DefaultActivity.java). 

## Register with Google
Afterward you have to register your device with Google:

Find your Google Services Framework ID (e.g. via [the DeviceID app](https://www.apkmirror.com/apk/evozi/device-id/) and register your device [at Google](https://www.google.com/android/uncertified/). It can take a couple of minutes before you can actually login to your Google account via the play store.


## Notes
Chromecast receiver (AndroidMediaShell) will not work. Don't know why yet.