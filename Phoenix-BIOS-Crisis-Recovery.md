Apparently the Phoenix BIOS has a secret feature that allows users to install BIOSes by putting the one from the Lenovo website on a memory stick. 

The BIOS chip probably has a secret permanent section containing the necessary keys for injection, and secret permanent code that flashes the BIOS from the USB stick.

This might be a great way to recover the vendor BIOS on Coreboot systems, if the backup was accidentally deleted. This is useful for reviving bricked ATI boards, which depend on a unique VGABIOS for Coreboot to work. It's worth a shot. 

### Case Study - Restoring factory BIOS on ATI T60

While experimenting with SeaBIOS and Coreboot one of my ATI T60 boards, I accidentally deleted the factory BIOS. This is problematic, since the BIOS dump is unique to the machine, and I was planning to sell it immediately afterward.

But apparently, every Phoenix BIOS has a secret ability; The BIOS Crisis Recovery. Just load up a USB stick with the fresh Lenovo BIOS from the internet, and the program will not only install the BIOS; it will modify it with the machine's unique configuration IDs, effectively regenerating the original factory BIOS.

### Sources

* [MyDigitalLife - T420 Possible Recovery Method](http://forums.mydigitallife.info/threads/5866-LENOVO-(IBM)-Bioses-especially-Thinkpad?p=443784&viewfull=1#post443784)
  * [MyDigitalLife - T500 Recovery](http://forums.mydigitallife.info/threads/870-Bios-Recovery-Procedures/page46?p=261775&viewfull=1#post261775)
* [MyDigitalLife - BIOS Recovery Procedures](http://forums.mydigitallife.info/threads/870-Bios-Recovery-Procedures)
  * [ThinkPad-Forum.de - Phoenix Crisis BIOS Recovery](http://thinkpad-forum.de/threads/52639-Phoenix-Crisis-Bios-Recovery)
  * [Lenovo Forums - Lenovo BIOS Recovery for IdeaPads](https://forums.lenovo.com/t5/IdeaPad-S-series-Netbooks/LENOVO-BIOS-RECOVERY/td-p/332989)
  * [ThinkPad Forums - ThinkPad T43 BIOS Recovery](http://forum.thinkpads.com/viewtopic.php?f=2&t=100075)
* [NotebookReview - BIOS Recovery Methods](http://forum.notebookreview.com/sager-clevo/326954-case-you-kill-your-phoenix-bios-bios-recovery-methods.html)
  * [NotebookReview - How to recover from bad BIOS flash (Phoenix BIOS Only)](http://forum.notebookreview.com/alienware/404987-how-recover-bad-bios-flash-phoenix-bios-only-7.html)