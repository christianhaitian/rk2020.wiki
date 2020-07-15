# Q. I was using Paragon software to add, remove, or modify files on the SD card and now my unit won't boot with the card.  What could be wrong?
## A. The most probable issue is a corrupted ext4 partition on the SD card.  There's been a common occurrence of Paragon corrupting the ext4 partition on SD cards.  It's best to use a Linux machine (or a Linux VM) to manage files on the ext4 partition of the SD card.  You can try to fix the ext4 partition by following the steps in [this link](https://www.platfrastructure.life/post/rpi_boot_repair/), or simply reimage the card.  The [TheRA 2.4 NTFS](https://github.com/christianhaitian/rk2020/wiki/TheRA-2.4-NTFS-(Updated-7-11-2020)) image linked from this wiki provides a NTFS partition for the Roms and Bios folder that is easily accessible from Windows without any additional software and is easier for managing such files as you don't have to have a Linux machine or VM.

 ### The other possible issues are:
  - The SD card itself is bad.  The original SD card that comes with these units are of unknown quality and are most likely low quality.  
  - The SD card reader on the RK2020 may be bad.  At which point, you would need to repair, replace, or return the unit.

# Q. What are the global event keys and emulator event keys in TheRA 2.4 NTFS?
## A. For the global system events and default retroarch hotkeys see [this image](https://github.com/christianhaitian/rk2020/blob/master/rk2020_hotkeys.png?raw=true).  

For Drastic (NDS emulator)

- L2: screen swap between upper and lower DS screens
- R2: stylus tap
- Joystick: Move the stylus 
- Select: Drastic menu

To exit the emulator, do so through the Drastic menu.

For PPSSPP (PSP emulator)

- R2: PPSSPP Menu

To exit the emulator, do so through the PPSSPP menu.

# Q. I can't seem to insert coins in some MAME games.  How do I fix this?
## A. For some reason, select for credit doesn’t work for some games in MAME.  If you change the coin button to something else like R2 or L2, it works.  You can do this by going into the retroarch menu (Select+X), then Controls, then Port 1 Controls, then select an alternate coin button.  You can save this setting by going back to the controls menu and selecting one of the 3 save options.