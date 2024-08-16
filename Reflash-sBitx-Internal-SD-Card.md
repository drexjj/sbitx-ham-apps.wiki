This method allows the ability to reflash any valid sBitx OS IMG file to your internal SD card without opening the case.

Required:
* Blank USB storage drive 32GB or larger
* sBitx OS IMG file
* Windows/Mac/Linux computer
* sBitx with internet connection

Time:
This process takes about 20 minutes from start to finish.


1. Download the 64 bit file from https://drive.google.com/file/d/1iKBfC7EXmpYPN3J1Kgc4rJ3MWm7F6KCJ
2. Download the sBitx OS Upgrade utility from 
3. Extract sb64p1.img from the sb64p1.img.xz file
4. Insert the blank USB storage drive in your computer
5. Copy the sb64p1.img to the USB storage drive
6. Eject/Remove the USB storage drive from the computer
7. Power up your sBitx
8. Place the USB storage drive into an open USB port on the sBitx
9. Cancel any popup messages about mounting or ejecting the drive.
10. Open terminal and type:
```console
wget https://tinyurl.com/sbosflash && chmod +x sbosflash && sudo ./sbosflash
```
**VERY IMPORTANT!! DO NOT TOUCH ANYTHING OR ATTEMPT TO OPEN FILES DURING THE PROGRESS OR YOU COULD CORRUPT YOUR SD CARD!!!!!**

11. Wait until you are prompted to press the ENTER key to reboot
12. Remove the USB storage drive
13. Then press any key to reboot the system. It will reboot twice on it's own to reconfigure the OS.