Apparently the Phoenix BIOS has a secret feature that allows users to install BIOSes by putting the one from the Lenovo website on a memory stick. 

The BIOS chip probably has a secret permanent section containing the necessary keys for injection, and secret permanent code that flashes the BIOS from the USB stick.

This might be a great way to recover the vendor BIOS on Coreboot systems, if the backup was accidentally deleted. This is useful for reviving bricked ATI boards, which depend on a unique VGABIOS for Coreboot to work. It's worth a shot. 

### Case Study - Restoring factory BIOS on ATI T60

While experimenting with SeaBIOS and Coreboot one of my ATI T60 boards, I accidentally deleted the factory BIOS. This is problematic, since the BIOS dump is unique to the machine, and I was planning to sell it immediately afterward.

But apparently, every Phoenix BIOS has a secret ability; The BIOS Crisis Recovery. Just load up a USB stick with the fresh Lenovo BIOS from the internet, and the program will not only install the BIOS; it will modify it with the machine's unique configuration IDs, effectively regenerating the original factory BIOS.

### The Setup

* The BIOS flasher will not run without **a fully charged battery** and **power adapter** plugged in.
* A decent **USB Drive or USB Floppy Disk** should be used. 
  * USB Floppy Drives are the only things that are guaranteed to work.
  * _The BIOS just doesn't like certain USB drives._ The general rule of thumb is that if you can boot to Linux with the USB stick, it should work. But sometimes it has issues with drives larger than 2GB, other times there's no issue. A few users have found more success with SDCards, but USB sticks are often a crapshoot.
* A **32-bit version of Windows** is required to run WinCrisis. 
  * If you want to preserve your existing 64-bit OS, try using a Windows 8 liveCD (Windows 7 and XP liveCDs are not recommended due to their poor driver support).

## Method 1: WinCrisis

The Phoenix BIOS Crisis Recovery can be used on all ThinkPads from T420 and before; and maybe even HP and Acer machines (though it has only been tested on T500, T43, and X200). However, some steps and keyboard combinations may differ, so YMMV.

### The Tools

* **ThinkPad Factory BIOS Installer** - You can get it from the Lenovo website. Just find the right one for your laptop.
* `e_bcpvpw.exe` - Use this to extract a `.FL1` BIOS archive to use with WinCrisis.
* **WinCrisis** - The powerful tool itself, made by Phoenix for BIOS recovery by their technicians. This tool is used to create a USB flash drive, or floppy disk.
  * [University of Marburg - ThinkPad T43 WinCrisis Recovery](http://www.staff.uni-marburg.de/~schmitzr/T43_recovery.zip) - It's not restricted to the T43, it was just used with it.

### The Procedure

1. Download the latest ThinkPad BIOS for your machine, from the Lenovo website.
  * Make sure to "Install" the files to an easily accessible folder, like the Desktop.
1. Use `e_bcpvpw.exe` to unpack the `.FL1` packed BIOS. Rename it to `BIOS.WPH`.
  * Unpacking might not be necessary, [as described here.](https://forums.lenovo.com/t5/SL-Series-ThinkPad-Laptops/BIOS-Recovery/td-p/912391) But on older machines, WinFlash16 requires uncompressed BIOS files, so YMMV.
2. Use **WinCrisis** tool to make a bootable USB stick or floppy disk. Use your own machine's `BIOS.WPH`.
  * When creating the stick/floppy, select from **Folder Options** to view hidden files and delete the file `config.sys` if present; which may cause recognition issues.
  * On bootable floppies, if the BIOS file is too large for the floppy, use the option **Compress the BIN File**.
3. Insert the stick/floppy and turn on the machine. It will start reflashing automatically, and the stick/floppy LED indicator will flash. 
  * Generally, if the BIOS is bricked and beeping at boot, no key combos like `Fn/Win` + `F/B/R/K/Esc` are necessary. Though YMMV. The key combo might be necessary if the BIOS is still partially functional.
4. Leave the machine alone, and wait at least 15 minutes after the stick/floppy LED stops flashing.
5. Reboot the machine. Go straight into BIOS setup, and set the time. The BIOS has now been recovered.

## Method 2: Petar's Manual Creation

If you prefer to make the USB stick/floppy without the WinCrisis tool, try this method. Obviously, there might be more issues along the way.

### The Tools

* [Petar's](http://forums.mydigitallife.info/threads/870-Bios-Recovery-Procedures) Phoenix Recovery RAR

### The Procedure

1. Download the latest ThinkPad BIOS for your machine, from the Lenovo website.
  * Make sure to "Install" the files to an easily accessible folder, like the Desktop.
1. Use `e_bcpvpw.exe` to unpack the `.FL1` packed BIOS. Rename it to `BIOS.WPH`.
  * Unpacking might not be necessary, [as described here.](https://forums.lenovo.com/t5/SL-Series-ThinkPad-Laptops/BIOS-Recovery/td-p/912391) But on older machines, WinFlash16 requires uncompressed BIOS files, so YMMV.
3. Use the **HP USB Disk Storage Format Tool** to format the USB stick/floppy to FAT16.
4. Copy the file `BIOS.WPH` to the root of the USB Stick/floppy.
  * When creating the stick/floppy, select from **Folder Options** to view hidden files and delete the file `config.sys` if present; which may cause recognition issues.
3. Insert the stick/floppy and turn on the machine. It will start reflashing automatically, and the stick/floppy LED indicator will flash. 
  * Generally, if the BIOS is bricked and beeping at boot, no key combos like `Fn/Win` + `F/B/R/K/Esc` are necessary. Though YMMV. The key combo might be necessary if the BIOS is still partially functional.
4. Leave the machine alone, and wait at least 15 minutes after the stick/floppy LED stops flashing.
5. Reboot the machine. Go straight into BIOS setup, and set the time. The BIOS has now been recovered.

### Sources

* [MyDigitalLife - T420 Possible Recovery Method](http://forums.mydigitallife.info/threads/5866-LENOVO-(IBM)-Bioses-especially-Thinkpad?p=443784&viewfull=1#post443784)
  * [MyDigitalLife - T500 Recovery](http://forums.mydigitallife.info/threads/870-Bios-Recovery-Procedures/page46?p=261775&viewfull=1#post261775)
* [MyDigitalLife - BIOS Recovery Procedures](http://forums.mydigitallife.info/threads/870-Bios-Recovery-Procedures)
  * [ThinkPad-Forum.de - Phoenix Crisis BIOS Recovery](http://thinkpad-forum.de/threads/52639-Phoenix-Crisis-Bios-Recovery)
  * [Lenovo Forums - Lenovo BIOS Recovery for IdeaPads](https://forums.lenovo.com/t5/IdeaPad-S-series-Netbooks/LENOVO-BIOS-RECOVERY/td-p/332989)
  * [ThinkPad Forums - ThinkPad T43 BIOS Recovery](http://forum.thinkpads.com/viewtopic.php?f=2&t=100075)
* [NotebookReview - BIOS Recovery Methods](http://forum.notebookreview.com/sager-clevo/326954-case-you-kill-your-phoenix-bios-bios-recovery-methods.html)
  * [NotebookReview - How to recover from bad BIOS flash (Phoenix BIOS Only)](http://forum.notebookreview.com/alienware/404987-how-recover-bad-bios-flash-phoenix-bios-only-7.html)
* [](http://forums.mydigitalonline.com/threads/870-Bios-Recovery-Procedures?p=26249&viewfull=1#post26249)