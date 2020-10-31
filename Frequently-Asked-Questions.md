# Table of Contents:

1. [How do I SSH into TheRA NTFS?](https://github.com/christianhaitian/rk2020/wiki/Frequently-Asked-Questions#q-how-do-i-ssh-into-thera-ntfs)
2. [I was using Paragon software to add, remove, or modify files on the SD card and now my unit won't boot with the card.  What could be wrong?](https://github.com/christianhaitian/rk2020/wiki/Frequently-Asked-Questions#q-i-was-using-paragon-software-to-add-remove-or-modify-files-on-the-sd-card-and-now-my-unit-wont-boot-with-the-card--what-could-be-wrong)
3. [What are the global event keys and emulator event keys in TheRA NTFS?](https://github.com/christianhaitian/rk2020/wiki/Frequently-Asked-Questions#q-what-are-the-global-event-keys-and-emulator-event-keys-in-thera-ntfs)
4. [I can't seem to insert coins in some MAME games.  How do I fix this?](https://github.com/christianhaitian/rk2020/wiki/Frequently-Asked-Questions#q-i-cant-seem-to-insert-coins-in-some-mame-and-cps-games--how-do-i-fix-this)
5. [What is a SPI and how do I update it?](https://github.com/christianhaitian/rk2020/wiki/Frequently-Asked-Questions#q-what-is-a-spi-and-how-do-i-update-it)
6. [Can the mouse pointer that's always visible in the upper right corner of Drastic (NDS Emulator) be removed?](https://github.com/christianhaitian/rk2020/wiki/Frequently-Asked-Questions#q-can-the-mouse-pointer-thats-always-visible-in-the-upper-right-corner-of-drastic-nds-emulator-be-removed)
7. [How can I check if I've got a fake RK2020 unit or not?](https://github.com/christianhaitian/rk2020/wiki/Frequently-Asked-Questions#q-how-can-i-check-if-ive-got-a-fake-rk2020-unit-or-not)
8. [My unit doesn't seem to boot from the SD card anymore.  What could be the issue?](https://github.com/christianhaitian/rk2020/wiki/Frequently-Asked-Questions#q-my-unit-doesnt-seem-to-boot-from-the-sd-card-anymore--what-could-be-the-issue)
9. [How do I change emulator cores in TheRA NTFS?](https://github.com/christianhaitian/rk2020/wiki/Frequently-Asked-Questions#q-how-do-i-change-emulator-cores-in-thera-ntfs)
10. [How do I scrape roms using screenscraper in TheRA NTFS?](https://github.com/christianhaitian/rk2020/wiki/Frequently-Asked-Questions#q-how-do-i-scrape-roms-using-screenscraper-in-thera-ntfs)
11. [How can I make text look better in certain games and systems in TheRA NTFS?](https://github.com/christianhaitian/rk2020/wiki/Frequently-Asked-Questions#q-how-can-i-make-text-look-better-in-certain-games-and-systems)
12. [How can I access a terminal physically on TheRA-NTFS](https://github.com/christianhaitian/rk2020/wiki/Frequently-Asked-Questions#q-how-can-i-access-a-terminal-physically-on-thera-ntfs)

## Q. How do I SSH into TheRA NTFS?
### A. You must have a compatible USB wifi dongle plugged in.  See [this link](https://github.com/retrogamehandheld/oga/wiki/Frequently-Asked-Questions#what-wifi-adapters-work) for a compatible list of USB wifi dongles.  You then will need to do the following:
- Go to the **Odroid Options** menu and select **WIFI**.  
- Then hit the **R1** button to go to the **+** sign and click the A button to add your wifi details.  
- Once completed, you can then check **NETWORK INFO** for the assigned IP to your device.  
  -  _Be aware that the assigned IP address will show a slash then a number (most likely a 24).  That just represents the network block size, not the ssh port number._  The default ssh port number is 22.  
- Be sure to select **Enable Remote Services** so that SSH is enabled before attempting to connect.  
- User and Password credentials are odroid/odroid.
## Q. I was using Paragon software to add, remove, or modify files on the SD card and now my unit won't boot with the card.  What could be wrong?
### A. The most probable issue is a corrupted ext4 partition on the SD card.  There's been a common occurrence of Paragon corrupting the ext4 partition on SD cards.  It's best to use a Linux machine (or a Linux VM) to manage files on the ext4 partition of the SD card.  You can try to fix the ext4 partition by following the steps in [this link](https://www.platfrastructure.life/post/rpi_boot_repair/), or simply reimage the card.  The [TheRA NTFS](https://github.com/christianhaitian/rk2020/wiki/TheRA-NTFS-(Updated-10-16-2020)) image linked from this wiki provides a NTFS partition for the Roms and Bios folder that is easily accessible from Windows without any additional software and is easier for managing such files as you don't have to have a Linux machine or VM.

 ### The other possible issues are:
  - The SD card itself is bad.  The original SD card that comes with these units are of unknown quality and are most likely low quality.  
  - The SD card reader on the RK2020 may be bad.  At which point, you would need to repair, replace, or return the unit.

## Q. What are the global event keys and emulator event keys in TheRA NTFS?
### A. ![](https://github.com/christianhaitian/rk2020/blob/master/rk2020_hotkeys.png?raw=true)  

**For Drastic (NDS emulator)**

- L2: screen swap between upper and lower DS screens
- R2: stylus tap
- Joystick: Move the stylus 
- Select: Drastic menu

To exit the emulator, do so through the Drastic menu.

**For Pico-8**

To exit the system, hit the Start button then Option then select Shutdown.

For PPSSPP (PSP emulator)

- R2: PPSSPP Menu

To exit the emulator, do so through the PPSSPP menu.  Starting with TheRA NTFS v2.3, you can also hit Select and Start together to exit the emulator as well.

**For Mupen64plus standalone emulator**

![](https://github.com/christianhaitian/rk2020/blob/master/rk2020_mupen64plus_standalone_keys.jpg?raw=true)  

- Select+Start: Exit Emulator
- Select+R1: Save State
- Select+L1: Load State
- Select+A: Pause/Unpause Emulator

## Q. I can't seem to insert coins in some MAME and CPS games.  How do I fix this?
### A. For some reason, select for credit doesn’t work for some games in MAME and CPS.  If you change the coin button to something else like R2 or L2, it works.  Below are the instructions you can follow to do this:

- Launch the MAME or CPS game that's having the coin issue.
- Go into the retroarch menu by hitting Select+X.  
- Then go to Controls.
- Then go to Port 1 Controls.
- Select an alternate coin button.
   - You can save this setting by going back to the controls menu and selecting one of the 3 save options.
- Hit Select+X to exit the retroarch menu or hit the B button to go back and hit the resume option.

## Q. What is a SPI and how do I update it?
### A. In simplest terms, it functions like a bios of the unit.  As of 7/16/2020, the only update available is one that allows the unit to be charged while off.  

**!!!ATTENTION!!! Do not update new revision units with this SPI.  New revision units do not need this update and may be negatively impacted by this update.**  

To update the SPI, follow the instructions below:
1. Downloaded this [rk2020 spi update](https://mega.nz/file/RwgV0RhT#OvH-4zF_OVKtaxxJ6EN3930RCfvMFQD2TDds2uZhvRs) ([Alternative link in case the mega link stops working unexpectedly](https://github.com/christianhaitian/rk2020/raw/master/uboot%20for%20%20rk2020%20beta-2020-06-10.zip))
2. Unzip (Only if you downloaded it from the alternative link.  The regular mega link is not zipped.) and burn the spi update firmware image on a separate blank micro SD card using a media imaging tool such as [win32diskimager](https://sourceforge.net/projects/win32diskimager/), [Etcher](https://www.balena.io/etcher/), or [DD in Linux](https://www.geeksforgeeks.org/dd-command-linux/).
   - A micro SD card as small as 1GB will work as the firmware image is less than 50MBs in size.
3. Power off the rk2020, insert the spi imaged micro SD card into the device, power it on, you should see it begin to update the spi on the unit.
4. Once completed, the device will turn off.  You can then remove the spi imaged micro SD card, reinsert your preferred distro disk and enjoy. 
   - Note that it seems that a valid micro sd card with a working distro has to be inserted into the device for it to be able to charge in off state.
   - Some users may experience issues with being able to flash the spi (spi flash probe fail), this is caused by a faulty reset [switch](https://github.com/christianhaitian/rk2020/blob/master/rk2020_reset_button_installed.PNG?raw=true).  If you remove the back of the device, you can just clip ([small side cutters](https://www.amazon.com/Electrical-Cutting-Internal-Cutters-Running/dp/B071R2M513/ref=sr_1_3?dchild=1&keywords=flush+cutting+side+cutter&qid=1592831915&s=power-hand-tools&sr=1-3) are helpful here) the posts of the reset switch and [remove it](https://github.com/christianhaitian/rk2020/blob/master/rk2020_reset_button_uninstalled.PNG?raw=true).  Make sure none of the posts are touching each other or anything else metallic.  Close it up, then attempt to flash it again.  

## Q. Can the mouse pointer that's always visible in the upper right corner of Drastic (NDS Emulator) be removed?
### A. As of the writing of this entry (7/16/2020), it can not be removed.  It’s unfortunately a "feature" of the emulator for the time being.

## Q. How can I check if I've got a fake RK2020 unit or not?
### A. If you're using TheRA NTFS v2.3 or newer, you can use the RK2020 Genuine Check tool in the Emulationstation options menu.  
To manually check this, you can verify the CPU specs via ssh by doing `cat /proc/cpuinfo` you want to see the following ![](https://github.com/christianhaitian/rk2020/blob/master/valid_chip.png?raw=true)
For memory, you can check memory amount via top command.
You want to see this amount total ![](https://github.com/christianhaitian/rk2020/blob/master/valid_mem.png?raw=true) 
This is based on using the TheRA distro.

## Q. My unit doesn't seem to boot from the SD card anymore.  What could be the issue?
### A. It could be one of the following issues:

   * It could be either your SD card is corrupted, failing, or has failed.  It is recommended that you use a good name brand SD card such as Sandisk, Samsung, or PNY.  For a dependable list of good name brand cards, please check this [link](https://www.techradar.com/news/best-sd-and-microsd-memory-cards).  Make sure to buy your SD cards from a trusted retail source.  In the United States of America, Wal-Mart, Best Buy, and Target are good sources.  Online, SD cards shipped and sold by Amazon are best.  Example of such is in this [link](https://www.amazon.com/Samsung-Electronics-microSDXC-Adapter-MB-ME256HA/dp/B08879MG33/ref=sr_1_1?dchild=1&keywords=evo%2Bselect&qid=1596658478&sr=8-1&th=1)
   * It could be that you're unit's battery is low on charge and you need to charge it.  Make sure you let it completely charge.  
   * It could be that the unit's battery is bad.  The included stock battery is of low quality and doesn't maintain battery life consistently among sold units.  
   * It could be that your unit has suffered a component failure failure.  At this point, you'll need to contact rkconsole.com for the original seller you purchased the unit from for further assistance for a replacement or refund if available.

## Q. How do I change emulator cores in TheRA NTFS?
### A. Do the following:
For an entire system library:
 - Hit the **Start button**, then hit A on **Emulator Settings**. 
- Select the system you'd like to change the emulator core for then hit A.  
- For emulator, select either retroarch or retroarch32.  For core, select your preferred core.

Per game:
- Highlight the game then hit the **Select button** then hit A.  
- Go to **Edit This Game's Metadata** then go to Emulator and select retroarch or retroarch32 then go to core and select preferred core.  
- Then save the selection.

## Q. How do i scrape roms using screenscraper in TheRA NTFS?
### A. You'll need a screenscraper.fr account.  You can register for a free account at https://www.screenscraper.fr/.  Once you've completed that, enter your username and password that you created at the website in the screenscraper es menu then scrape away!  Note that if you pay for extra threads, it will increase the speed of scraping.  This is useful if you have a large rom collection.

## Q. How can I make text look better in certain games and systems?
### A. Try turning on the RGA Scaling feature.  There is a small difference from Bilinear filtering in that this feature does subpixel scaling instead of just smoothing (may look blurry) as bilinear filtering does.  This feature can be turned on while in game by going to the retroarch menu, then settings, then video, then scrolling down to the RGA Scaling option and hit A to turn it on.  The screen will blank for a few seconds and come back.  See if it improves the picture for you.

## Q. How can I access a terminal physically on TheRA-NTFS
### A. Do the following:

   *  With your wifi dongle plugged in and connected to wifi, ensure TheRA-NTFS is up to date by going to the Options menu and selecting Update.
   *  Plug in your usb keyboard.  The wifi dongle can be removed at this point if you're not using a usb hub.
   *  Exit EmulationStation by hitting Start, then Quit, then Quit Emulationstation.
   *  On your connected usb keyboard, hit alt-f2.
   *  You should now have a terminal login screen appear on the screen.  User: odroid Password: odroid
   *  If you'd like to go back to EmulationStation without restarting, do the following: `sudo systemctl restart emulationstation`