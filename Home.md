On June 26th, 2020, the certificate that backs connections to https://device.mobile.tesco.com/ expired. This causes all Tesco provided updates for Hudl 1 to fail to be served from this back end. On factory re-set the Hudl 1 setup wizard requires an update check to this back-end to complete successfully ... as this check fails, the wizard blocks, requesting the user to check their internet connection.  There is a more detailed write up of the issue on [Rob's site](https://rob.themayfamily.me.uk/hudl).

If all you want to do is get your Hudl 1 working again, and flashing new firmware feels too daunting, then see if you can get it going in 10 minutes by following [these instructions](https://rob.themayfamily.me.uk/hudl/hudl-fix).

Otherwise here are the instructions for getting going again with the TMF Custom ROM - a modified firmware for your Hudl 1 device:
- The easiest way: [Flashing from an SD Card](https://github.com/remay/tmf-hudl/wiki/Flashing-from-an-SD-Card)
- [Flashing from a Windows Computer using RockChip Batch Tool](https://github.com/remay/tmf-hudl/wiki/Flashing-from-a-Windows-Computer-using-RK-Batch-Tool)
- [Flashing from any Computer using a bootable USB Flash Drive](https://github.com/remay/tmf-hudl/wiki/Flashing-from-any-Computer-using-a-bootable-USB-Flash-Drive)

## What this custom firmware does

1. Removes the annoying start-up sound, and adds branding to the start-up splashscreen so that it's easy to tell that this modified firware is installed.
2. Disables the Setup Wizard, so that on first boot you end up directly at the desktop.  There are a few post install steps that you should take.
3. Removes the non-functional and Tesco branded apps (those that still work can be re-installed from the Play Store if you want them)
4. Removes the [T] Tesco launcher button from the navigation bar

Additional details on the changes made are available [here](https://github.com/remay/tmf-hudl/wiki/Detailed-changes-from-the-Stock-Tesco-ROM).

## Building your own ROM

Find out about the [Environment and Tools](https://github.com/remay/tmf-hudl/wiki/Tools-and-Environment-for-building-TMF-Custom-ROM) needed.

## Licensing

My work is released under a [MIT Licence](https://github.com/remay/tmf-hudl/blob/main/LICENSE).  If you make commercial use of this (or even if you just used it to rescue your old Hudl) then perhaps you'd consider buying me a coffee? [![ko-fi](https://www.ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/T6T62Q3TS)