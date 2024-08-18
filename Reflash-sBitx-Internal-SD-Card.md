This method allows the ability to reflash any valid sBitx OS IMG file to your internal SD card without opening the case.

### Please Note:

This method is not fool proof so please use at your own risk. If you run into issues, then the case will need to be opened and the SD card will need to be reflashed using the traditional method. You can also try power cycling the sBitx again to see if it clears up.




### Required:
* Blank USB storage drive 32GB or larger formatted as FAT32 or ext4
* sBitx OS IMG file
* Windows/Mac/Linux computer
* sBitx with internet connection

### Time:
This process takes about 20 minutes from start to finish.

### Procedure:

1. Download the 64 bit file from https://drive.google.com/file/d/1iKBfC7EXmpYPN3J1Kgc4rJ3MWm7F6KCJ
2. Extract **sb64p1.img** from the **sb64p1.img.xz** file using 7Zip or another archive utility
3. Insert the blank USB storage drive in your computer
4. Copy the **sb64p1.img** file to the USB storage drive
5. Eject/Remove the USB storage drive from the computer
6. Power up your sBitx
7. Place the USB storage drive into an open USB port on the sBitx
8. Cancel any popup messages about mounting or ejecting the drive.
9. Open terminal and type:
```console
wget https://tinyurl.com/sbosflash && chmod +x sbosflash && sudo ./sbosflash
```
**VERY IMPORTANT!! DO NOT TOUCH ANYTHING OR ATTEMPT TO OPEN FILES DURING THE PROGRESS OR YOU COULD CORRUPT YOUR SD CARD!!!!!**

10. Wait until you are prompted to press the ENTER key to reboot, then remove the USB storage drive
11. Then press any key to reboot the system. It will reboot twice on it's own to reconfigure the OS.