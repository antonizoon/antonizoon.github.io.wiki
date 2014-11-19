## MiniDV Tape Backup

## LTO Tape Backup

Store anywhere from 500GBs, or even 6.25 Terabytes of information on $35 tapes. That's nearly 1-2 cents per gigabyte! LTO tapes are a cheap and long-lasting data archival solution for video editors, webserver admins, or online archivists.

[Here's a great overview of the LTO format](http://wolfcrow.com/blog/what-is-lto-and-what-has-it-got-to-do-with-video/) and how it [benefits video production](http://www.hansoninc.com/the-lto-revolution-for-video-storage/), or virtually anyone who needs to safely store hundreds of gigabytes of data for decades to come.

### Choosing an LTO Type

Since LTO Drives were designed for the server market, it will be difficult to buy a drive as an individual; let alone at prices less than $100.

On the other hand, since organizations toss waves of old electronics all the time; you can easily find an LTO-3 (400/600GB) tape drive for $50 on eBay, and even less at your local surplus store. This is more than enough for a small-time archivist, and you can upgrade anytime. So choose the LTO level that fits your needs:

* **LTO-3** (400/600GB) - Costs around $50 used on eBay. You might need some SCSI to Expresscard/PCI Express/Thunderbolt adapters.
* **LTO-4** (800GB) - Drives cost around $150-375 used.
* **LTO-5** (1.5/3TB) - Drives cost around $1,000 used.
* **LTO-6** (2.5/6.25TB) - Drives generally cost around $3,500 new, and tapes $50 each. You might be able to find one used for $400.

Here's [a comparison chart.](http://www.maximummidrange.com/blog/lto-tape-comparison-charts/1883)

### Hooking up an LTO Drive

Now that you have an LTO Drive and some tapes; you need to use special adapters and cables to hook it up to a typical computer. Unfortunately, this can be somewhat [difficult.](http://www.larryjordan.biz/an-exercise-in-frustration/) But that's why this guide exists.

* **Laptops** -
  * SCSI - Not sure how to interface with this
  * **SAS to PCI** - [Info here?](http://blog.zorinaq.com/?e=10)
    * PCI to Expresscard - PE4L costs $90. Usually meant for GPUs, but works for LTO tapes as well.
  * **SAS to Expresscard** - The most popular method. [Instructions here.](http://www.smallersystems.com/blog/2014/03/bridging-expresscard-pcie-lto/)
  * **SAS to Thunderbolt** - The fastest, easiest method.
  * $3,500 - [MLogic MTape LTO-6](http://www.mlogic.com/products/mtape)
  * [Sal Guarisco's LTO Drive Connection System](http://www.larryjordan.biz/sal-guarisco-lto-drive/)
* **Desktops**
  * SCSI
  * **SAS to PCI** - An expansion card that gives your computer the ability to use SAS drives

And no, you can't just hook up [SAS to a SATA port.](http://serverfault.com/questions/510442/how-exactly-does-a-sas-sff-8087-breakout-cable-work-raid-connection-questions/510445#510445) They are different protocols.

### Storing Data

Now that your drive is set up, what format do you store data in?

We strongly recommend that you use free open-source tools and filesystems, such as LTFS. Everything else costs thousands of dollars, and might not last as long as your tapes will.

* LTFS

### Tape Tips

Remember that Tapes are a sequential access technology, unlike random-access hard drives. Therefore, tapes should be used for archival, not day-to-day usage. 

You dump your massive files in, and put the tape on the shelf when it's full. If you ever need to access the files again (perhaps after your hard drive got corrupted, or just to look at previous records), that's when you reach for the tape.