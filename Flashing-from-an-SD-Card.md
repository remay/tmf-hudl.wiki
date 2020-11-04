You need perform these steps (click to expand each step in turn):

<details>
<summary>Step 1: Download and unpack the TMF Custom ROM Firmware</summary>

Download the latest TMF Custom ROM from the [Releases page of this repository](https://github.com/remay/tmf-hudl/releases).
Extract the `.img` file from the download.
</details>

<details>
<summary>Step 2: Copy the TMF Custom ROM Image onto an SD Card</summary>

Format an SD card big enough to take the image (1.5GB is big enough) as FAT32.  Copy the `.img` file downloaded
in Step 1 to the SD card and **rename it `update.img`**.  [NOTE: Any FAT32 formatted SD Card will do (max 32GB according to the Hudl specifications) and there can be other files and directories on it, so long as the ROM is placed in the root of the drive and called `update.img`.]
</details>

<details>
<summary>Step 3: Flash your Hudl from the SD card</summary>

1. Turn off your Hudl, disconnect any USB cables and insert the SD card.
2. Boot your Hudl into 'Recovery' mode by holding down the  Vol+ button while pressing the Power button for about 5 seconds.  Let go of the power button, then let go of the Vol+ button.  If you've done this right then you'll see the recovery menu.

<p align="center"><img src="images/recovery-menu.png" alt="Initial Recovery Menu" width="250"/></p>

3. Connect your Hudl to a power supply.
4. Use the volume buttons to move up and down the list of options until the 'update rkimage from external storage' option is highlighted.  Select this option by clicking the power button.

<p align="center"><img src="images/recovery-menu-update-rkimage.png" alt="Initial Recovery Menu" width="250"/></p>

5. Wait for the new image to be flashed.   There are 2 possible sets of screens that may be seen depending on the version of the firmware currently on your device.
   - Path 1: You'll see a number of lines of yellow text appear on the screen telling you about the progress, and then when complete you'll see the first option in the blue list of options highlighted.  Move on to (6)
   - Path 2: You'll see a yellow line or 2 appear quickly and the device will reboot (screen will go blank).  Wait and it should re-boot to a screen with an animated Android logo and the text 'applying new firmware'.   Wait for the firmware to be applied and the device will re-boot through the 'Powered by Android' and 'Hudl' boot screens to the desktop.  At this point power off your device an re-enter the recovery menu (follow the instructions in (2) above), and continue to (6).
6. Scroll until the 'wipe data/factory rest option' is highlighted and select it by clicking the power key.  On the next screen select 'Yes - delete all user data'.  Finally once you return to the main options menu select 'reboot system now'.  Your Hudl should reboot through the 'Powered by Android' and 'Hudl' boot screens to the desktop.

</details>

<details>
<summary>Step 4: Perform the post-install steps</summary>

1. There is still a little bit of the old Tesco customisations left:  Step through the 3 screens answering 'No' to sharing with a child and 'OK' to the information.
2. Launch the Settings app from the App Drawer and:
    * Turn on/Set up a Wifi/internet connection
    * Check the 'Location access' settings, and agree to the privacy notice if needed.
    * Add a Google Account to the device (needed to allow the Play Store to connect and update)
3. Give the device a few minutes for the Play Store to update, and once updated launch it.  You can tell the update has happened as the Play Store Icon changes.
5. You should now get a notification to "Update Google Play Services".  Click on the notification and wait for the 'Google Play Services' page to open in the Play Store.  Click 'Update' on that page and allow the update to download and install.
6. The Play Store should now automatically update all the other apps - you can check on progress in the 'My apps & games' section of the Play Store.

Congratulations, you have turned an expensive paperweight back into a functioning Android Tablet.
</details>