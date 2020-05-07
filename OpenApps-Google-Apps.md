# OpenGapps Google Apps
Get the OpenGapps zip from [here](https://opengapps.org/) (ARM64/9.0).

The pico version is okay, the full version is too big for the space available on PPX620.
For tvstock version see [[OpenApps Google Apps TV]]

## Flashing zip file
Flashing initially fails invisiably due to OpenGapps thinking the PPX620 is a TV.
This can be fixed by setting `ro.build.characteristics=tv,tablet` in `/system/build.prop`.

I created two update zips that can be flashed that make (and revert) this modification for you. Get them from [releases v1.0](https://github.com/pvliesdonk/device_philips_ppx620/releases/tag/v1.0), then flash via TWRP in the following order.

- `3_update-pregapps.zip` -- this changes a property of the PPX620 from TV to Tablet
- the OpenGapps zip
- `4_update-postgapps.zip` -- this changes the property back again

## Register with Google
Afterward you have to register your device with Google:

Find your Google Services Framework ID (e.g. via [the DeviceID app](https://www.apkmirror.com/apk/evozi/device-id/) and register your device [at Google](https://www.google.com/android/uncertified/). It can take a couple of minutes before you can actually login to your Google account via the play store.
