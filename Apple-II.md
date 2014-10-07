The Apple ][ was the first complete home computer to hit American store shelves. It soon became historically significant as one of the longest lasting computer series, introduced in 1978 and chugging all the way to the late 80s.

## How to get your own Apple ][

A good price for a functional Apple ][ unit by itself (with disk drive, of course!) is $50-70. If it is bundled with extras (expansion cards, monitors, peripherals), higher prices might be a good deal. Avoid overpaying unless there are tons of extras bundled in, or it is an extremely rare unit.

> **Tip:** Sometimes these old home computers have yellowed over time, due to the deterioration of the flame retardant within. But don't bother paying top dollar for a pearly white case. Just [make some Retrobright](http://retr0bright.wikispaces.com/) and spread it over the case to clean that yucky color away.

* **Apple ][c** - If you're a first time buyer, the Apple ][c is strongly recommended, since it integrates all the important expansion cards into the motherboard; nowadays, those cards are rare and expensive.
  * **Apple \]\[c Plus** - This was the best Apple ][ ever produced (until the ][gs). It integrated a CPU accelerator card that allowed it to run at 10MHz, along with all the Apple ][c amenities. The only downside is that it uses a built-in 3.5-inch drive, while most Apple ][ software were stuck on 5-inch drives. This means that you will have to plug in a big 5-inch drive, or use disk images from the Apple ][ Pi. 
* **Apple \]\[e** - If you want an Apple ][ that really does look "retro", look for an Apple ][e. It is hands down the most common system, yet retains that old-timey feel.
  * Apple ][e machines shipped with two expansion cards; the 16K of additional RAM (giving you 64K), which allows you to use most of the Apple ][ programs; and the all important Floppy Disk driver.
* **Apple \]\[e and \]\[+** These were the very first Apple ][ machines made; and they're for collectors only. They're not as common and are hard to come across at a good price. Also, these machines require a ton of expansion cards to make them usable with most Apple ][ programs. Some of the earliest machines don't even include a floppy disk card, as Steve Wosniak hadn't invented them yet!

The [[Apple \]\[gs|Apple IIGS]] is final line of evolution in the Apple ][ series. It came with a very nice multi-color Trinitron display (while most Apple ][ systems had green screens), so this is probably the better bet if you want to use a Raspberry Pi with it. 

However, it is much closer to the 16-bit Amiga or later Macintoshes, than the ancient Apple ][ itself, so the ][GS gets [[it's own section.|Apple IIGS]]

### Apple ][gs

The Apple ][gs is final line of evolution in the Apple ][ series. It came with a very nice multi-color Trinitron display (while most Apple ][ systems had green screens), so this is probably the better bet if you want to use a Raspberry Pi with it. However, it is much closer to the Amiga or later Macintoshes, than the ancient Apple ][ itself.

While the Apple ][gs unit itself should cost only about $50; the peripherals can easily set you back a fortune. Try to find bundles, even if they are expensive. Peripherals are getting rarer.

* In order to see the full range of color that the ][gs can offer, an **AppleColor RGB Monitor** is required. There is no alternative, due to the ][gs's analog RGB plug. The similar looking Macintosh RGB monitor will not work, since it is Digital RGB.
  * [Some monitors from Hitachi, Panasonic, and Commodore (especially for the Amiga) might work](http://www.vintage-computer.com/vcforum/showthread.php?9082-Apple-IIGS-monitor-compatability), and are listed [here](http://support.apple.com/kb/TA36688?viewlocale=en_US), but some have their issues. The Apple ][gs design just doesn't look right without the correct monitor, anyway.
* Thankfully, the Apple ][gs is the first Apple computer to use **ADB mouse and keyboard**, so you can just grab one from any ol' Macintosh. However, the Apple ][gs mouse and keyboard has a unique "Snow White" design; so if you care about the aesthetics, try to find one bundled.
* Accelerator cards are vital for optimum system performance. These cards are extremely rare and expensive, so you'll probably only find one bundled with an Apple ][gs unit.
* RAM Cards are also extremely important, if not as rare and expensive. If you don't have enough RAM, you won't be able to witness the very best of the Apple ][gs library.

With the rarity of accelerator cards in mind, you might as well just use the Apple ][ Pi to emulate a ][gs with maximum CPU power and maximum RAM. The Apple ][ Pi can be plugged into the ][gs, through card or serial port.

## Apple II Pi

![](http://schmenk.is-a-geek.com/wordpress/wp-content/uploads/2013/10/a2pi-4.jpg)

The Raspberry Pi is a $25 Linux ARM PC, which has rekindled the command-line "home computer" market in a cheap new form. When Apple ][ enthusiasts chalked up the features they wanted in a proposed modern Apple ][ successor; the Raspberry Pi fit all the criteria, 10 years later.

The most important mod you can do with the Apple ][ is to plug in a Raspberry Pi through the serial port. This allows the Raspberry Pi to access the keyboard, any Apple ][ peripherals, and even use the disk drive. 

The Raspberry Pi can also send disk images to the Apple ][. Better yet, it can even emulate a max speed, max RAM Apple ][GS

There are three methods to get a serial connection:

* **Preprinted Apple \]\[ Pi Upgrade Card** - You can buy a nice little preprinted Apple ][ Pi card from Ultimate Apple ][ for $70 ($120 bundled with RPi and all cables).
* **Build your own Apple \]\[ Pi Upgrade Card** - Since the Apple ][ Pi card schematics are open source, you can wire your own card using a $5 Apple ][ breadboard card, the serial chip, a soldering iron, and tons of wires.
* **SuperSerialCard to RS232 converter** - This is the cheapest method; and how Apple ][ Pi was originally developed. You just plug the RPi into the Apple ][ with a serial cable. While the concept is not as jaw-dropping as literally plugging the Raspberry Pi as an expansion card, all the features and performance is exactly the same.
  * This is the only method compatible with the Apple ][c; obviously because the Apple ][c has no space for expansion cards.

## My Apple ][e

![Apple IIe](http://i.imgur.com/BUCpBG2.jpg)

I bought my Apple ][e from a liquidation auction, with a monitor and a single disk drive for $80 (local pickup, so no shipping costs). 

Unfortunately, when I finally managed to bring it home, I found that the `5` keystem was broken. Perhaps it was damaged during transit. Worse yet, the 5-key was also stuck, making it impossible to type in any commands.

Normally, I would have just replaced that one broken key. [Unfortunately, the keys are soldered in and are difficult to remove](http://www.applefritter.com/content/restoring-apple-iie-keyboard); and it is [a white keystem](http://www.classic-computers.org.nz/blog/2011-04-28-apple-iie-adventures2.htm), which I can't even find. Perhaps I could try and remove the keystem, though how would I remove that safely?

I took the easy way out, shelling out about $30 for a new keyboard, which was not fun. But at least it came with the Apple ][e Enhanced case, which adds a keypad. Apparently [it works out of the box without having to reflash the keyboard chip.](http://www.applefritter.com/content/apple-iie-keyboard-motherboard-compatibility)

In any case, this Apple ][e did not come with a SuperSerialCard (costs $30-50 on eBay), and I just wasn't willing to blow another $70 on the Apple ][ Pi card; which was sold out anyway. 

Off to eBay it goes. It sold for $130-200, which is a nice profit for all the troubles I went through. Heck, it even paid for my Apple ][c.

## My Apple ][c

The Apple ][c is a smaller, lighter, prettier version of the Apple ][, using the "Snow White" design language. Although it has no expansion card slots, it integrates all 64K RAM, mouse ports, and SuperSerialCard features into the motherboard itself; so you've got the basics down.

Although the lack of expansion ability was scandalous at the time; Nowadays, ironically, an Apple ][c is more economical than the Apple ][e for the new collector, especially since Apple ][ expansion cards are a pain to find.