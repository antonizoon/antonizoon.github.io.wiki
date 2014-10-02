I bought a bricked T430 Nvidia motherboard off of eBay for just $28; in an attempt to experiment with Coreboot, and the legendary T420 keyboard layout mod. 

### Recoverability Analysis

Granted, I am gambling that the VGABIOS, Intel ME, and EC firmware are recoverable. (Thankfully, I only spent $28 on it.)

If the VGABIOS is unrecoverable, the motherboard is basically useless (unless I can somehow get Coreboot to use Intel Graphics in dual-graphics mode). But it's worth a shot; I'm armed with ucupsz's BIOS backup.

[If you can recover the unique IDs and security signatures from the BIOS](http://forum.thinkpads.com/viewtopic.php?p=695921#p695921), you could just inject it into someone else's backup.

### Secret Phoenix BIOS recovery Method

However, there might be a saving grace, without any hardware flashing necessary. Apparently the Phoenix BIOS has a secret feature that allows users to install BIOSes by putting the one from the Lenovo website on a memory stick. 

The BIOS chip probably has a secret permanent section containing the necessary keys for injection, and secret permanent code that flashes the BIOS from the USB stick.

This might be a great way to recover the vendor BIOS on Coreboot systems, if the backup was accidentally deleted. It's worth a shot. 

Better yet, *this might just be a method to flash custom BIOSes on T430/X230/T440 without hardware flashing!*

> It seems like phoenix doesnt actually restore your bios, it just sideloads it as if it was a secondary emulated bios (like the legacybios) to allow you to boot into the os and flash a proper noncorrupted bios. At least this is what I assume by looking at FvRecovery an cap packages.  
> [Source](https://www.bios-mods.com/forum/Thread-UEFI-Dell-XPS-15z-L511z-modded-BIOS-and-HOWTO?pid=49880#pid49880)

#### The UEFI Phoenix BIOS Crisis Recovery Files

In order to use the UEFI Phoenix BIOS Crisis Recovery method, we have to find the necessary files:

* `BIOS.cap`
  * Is this the BIOS image itself? 
  * [With a probability of 90% I can say that the recovery file should be named BIOS.cap and probably should be the entire capsule.](https://www.bios-mods.com/forum/Thread-UEFI-Dell-XPS-15z-L511z-modded-BIOS-and-HOWTO?pid=49962#pid49962)
* `PFlash.efi`
* ` CrisisRecovery.efi`
  * According to [this post](http://forums.mydigitallife.info/threads/870-Bios-Recovery-Procedures?p=433086&viewfull=1#post433086), `CrisisRecovery.efi` can be found inside [a Toshiba BIOS archive.](http://support1.toshiba-tro.de/tedd-files2/0/////bios-20110513105955.zip) Use 7zip to extract the EXE file. 

---

* Source: [MyDigitalLife.info - Hunting down UEFI Crisis Recovery Files](http://forums.mydigitallife.info/threads/870-Bios-Recovery-Procedures/page82)
* Source: [BIOS-Mods - UEFI Dell XPS Modded BIOS Howto](https://www.bios-mods.com/forum/Thread-UEFI-Dell-XPS-15z-L511z-modded-BIOS-and-HOWTO)
  * [Discovery of the Crisis Recovery Method](https://www.bios-mods.com/forum/Thread-UEFI-Dell-XPS-15z-L511z-modded-BIOS-and-HOWTO?pid=49824#pid49824)

#### Sources
* [MyDigitalLife.info - Phoenix Winflash Recovery for UEFI Systems](http://forums.mydigitallife.info/threads/529-Bios-Tools/page22?p=431531&viewfull=1#post431531) - However, TTFA warns that the needed files are not yet available on the net.
  * [Packard Bell - EasyNote NS11HR SERVICE GUIDE](ftp://ftp.packardbell.com/pub/itemnr/CS264B00/SG_ENNS11HR.pdf) - Check Page 34 (Page 28 in internal numbering) for instructions on creating the Phoenix BIOS recovery flash drive.
  * [Acer Aspire 4350 Service Manual - UEFI BIOS Crisis Recovery](http://www.manualslib.com/manual/232524/Acer-Aspire-4350.html?page=105)
* [MyDigitalLife - T420 Possible Recovery Method](http://forums.mydigitallife.info/threads/5866-LENOVO-(IBM)-Bioses-especially-Thinkpad?p=443784&viewfull=1#post443784)
  * [MyDigitalLife - T500 Recovery](http://forums.mydigitallife.info/threads/870-Bios-Recovery-Procedures/page46?p=261775&viewfull=1#post261775)
* [MyDigitalLife - BIOS Recovery Procedures](http://forums.mydigitallife.info/threads/870-Bios-Recovery-Procedures)
  * [ThinkPad-Forum.de - Phoenix Crisis BIOS Recovery](http://thinkpad-forum.de/threads/52639-Phoenix-Crisis-Bios-Recovery)
  * [Lenovo Forums - Lenovo BIOS Recovery for IdeaPads](https://forums.lenovo.com/t5/IdeaPad-S-series-Netbooks/LENOVO-BIOS-RECOVERY/td-p/332989)
  * [ThinkPad Forums - ThinkPad T43 BIOS Recovery](http://forum.thinkpads.com/viewtopic.php?f=2&t=100075)
* [NotebookReview - BIOS Recovery Methods](http://forum.notebookreview.com/sager-clevo/326954-case-you-kill-your-phoenix-bios-bios-recovery-methods.html)
  * [NotebookReview - How to recover from bad BIOS flash (Phoenix BIOS Only)](http://forum.notebookreview.com/alienware/404987-how-recover-bad-bios-flash-phoenix-bios-only-7.html)

### What is needed

Of course, it takes more than a motherboard to make a computer. I have to collect these components:

* **Socket G2 CPU (Ivy Bridge)** - I need some kind of cheap Ivy Bridge CPU for the motherboard to boot. I settled on the Pentium 2020M, which costs only $12.
* **A ThinkPad T430 Screen + Cable** (available) - I have a 1366x768 screen in storage (leftover after I replaced it with a 1600x900 screen), just need to get shipped over to my new place.
* **DDR3 RAM** (available) - Need a stick of RAM. I can just borrow one from one of my operational computers.
* **SATA Hard Drive** (available) - Need a spare SATA hard drive with GRUB2 + Linux on it.

### Analysis of the Keyboard Layout Situation

Apparently, modern BIOSes now outsource keyboard layout configuration, along with other low level processes, to the Intel ME/EC chip. This means that we would have to modify the firmware there to support new layouts such as the T420 keyboard. What a pain.