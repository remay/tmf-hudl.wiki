> :warning: **Data loss risk: This will wipe your device.**  
> Make sure you have a backup of any important data before you proceed!  

You need perform these steps (click to expand each step in turn):

<details>
<summary>Step 1: Download the thumbdrive image</summary>

Download the latest TMF Custom ROM thumbdrive image from the [Releases page of this repository](https://github.com/remay/tmf-hudl/releases).
The file will be named like `tmf-hudl-thumbdrive-vX.X.zip` Extract the `.img` file from the download.
</details>

<details>
<summary>Step 2: Burn the thumbdrive image to a USB flash (or hard) drive</summary>

Use [Rufus](https://rufus.ie/) (Windows only), [Etcher](https://www.balena.io/etcher/) (Multi-platform) or another image burning program to create a bootable  USB flash or hard drive.
</details>

<details>
<summary>Step 3: Boot a computer from the bootable USB drive</summary>

Turn off your computer and insert the USB drive into a USB port.   Turn on the computer and boot from the USB drive.  You may need to enter your computer BIOS to change the boot order and to enable 'legacy boot'.  Details of this are computer specific.

<p align="center"><img src="images/bios-1-hpbootscreen.png" alt="HP BIOS Screen" width="350"/><img src="images/bios-2-bootorder.png" alt="BIOS Boot Order Screen" width="350"/></p>
<p align="center"><img src="images/boot-1-syslinux.png" alt="Syslinux boot screen" width="350"/><img src="images/boot-2-tceboot.png" alt="Tiny Core Linux Boot Screen" width="350"/></p>
</details>

<details>
<summary>Step 4: Follow the on-screen instructions</summary>

Follow the instructions to connect your Hudl to the computer in flash mode, and flash your Hudl with the TMF Custom ROM.
1. Accept liability: press `y` and `<Enter>` to accept liability.

<p align="center"><img src="images/thumb-step1.png" alt="Step 1" width="350"/></p>

2. Connect your Hudl to the computer using a USB Cable and then, while holding the Vol+ button press the reset button through the hole on the back.  Press `<Enter>` to start flashing.

<p align="center"><img src="images/thumb-step2a.png" alt="Step 2: Waiting" width="350"/><img src="images/thumb-step2b.png" alt="Step 2: Wrogn mode" width="350"/><img src="images/thumb-step2c.png" alt="Step 2: Connected" width="350"/></p>

3. Wait for the flash to complete.  Press `<Enter>` to Reboot.

<p align="center"><img src="images/thumb-step3a.png" alt="Step 3: Start flash" width="350"/><img src="images/thumb-step3b.png" alt="Step 3: continue flashing" width="350"/><img src="images/thumb-step3c.png" alt="Step 3: flash finished" width="350"/></p>

4. Your Hudl should reboot twice.  The first time you should see the 'Powered by Andriod' boot screen and then the recovery console with some yellow text about 'formatting ...', and then after the second reboot you should see the 'Powered by Android' followed by the 'Hudl' boot screens.  You should end up at the Android desktop.   Click `<Enter>` to view the post-install step information.

<p align="center"><img src="images/thumb-step4.png" alt="Step 4" width="350"/></p>

5. Perform the post install steps

Perform the post-install steps (detailed below) before clicking `<Enter>` a final time to finish the flashing process.  Your computer should shut down and power off.  It is now safe to remove the USB drive.

<p align="center"><img src="images/thumb-step5.png" alt="Step 5" width="350"/></p>
</details>

<details>
<summary>Step 5: Perform the post-install steps</summary>

1. The TMF ROM still contains a small amount of residual Tesco Customisations which will appear only during the initial setup:  Step through the 3 screens answering 'No' to sharing with a child and 'OK' to the information.
2. Launch the Settings app from the App Drawer and:
    * Turn on/Set up a Wifi/internet connection
    * Check the 'Location access' settings, and agree to the privacy notice if needed.
    * Add a Google Account to the device (needed to allow the Play Store to connect and update)
3. Give the device a few minutes for the Play Store to update, and once updated launch it.  You can tell the update has happened as the Play Store Icon changes (from old on the left below, to new on the right).  If the Play Store doesn't appear to be updating, then launch it and wait again.

<p align="center"><img src="images/google-play-store-old.png" alt="Old Play Store Icon" width="116"/>&nbsp;<img src="images/google-play-store-new.png" alt="New Play Store Icon" width="116"/></p>

5. You should now get a notification to "Update Google Play Services".  Click on the notification and wait for the 'Google Play Services' page to open in the Play Store.  Click 'Update' on that page and allow the update to download and install.  You may also get a notification 'Google+ update required' - you can ignore this (or click it to dismiss it).

<p align="center"><img src="images/post-install-notifications.png" alt="Post install notifications" width="550"/></p>

6. The Play Store App should now automatically update all the other apps - you can check on progress in the 'My apps & games' section of the Play Store.  You will be notified for any apps for which you need to approve new permissions.
7. If you continue to have problems with the Play Store then try following [these steps](https://support.google.com/googleplay/answer/7513003). I've also been recommended the [Play Services Info app](https://play.google.com/store/apps/details?id=com.weberdo.apps.serviceinfo) to check the status and apply updates to Play Services (but haven't tried it myself).

Congratulations, you have turned an expensive paperweight back into a functioning Android Tablet.
</details>