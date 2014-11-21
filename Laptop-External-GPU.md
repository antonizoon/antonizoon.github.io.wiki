## Parts

### PCI Express Connection Board

* **BPlus Tech** - A great Taiwanese company with strong connections to the eGPU community. It's $50 more than the usual Chinese adapters, but quality control is significantly better in our experience.
  * $90 - [PE4C 2.1](http://www.hwtools.net/Adapter/PE4C%20V2.1.html) - Full 16x slot for GPUs.
  * $90 - PE4L 2.1 - Only a mini 4x slot, generally designed for PCI prototyping. You will need a riser for 16x GPUs.
* **EXP GDC** - A decent choice for the modder on a budget, since these Chinese-made adapter cards are $50 less than the PE4C. But note the pros and cons (see comparison thread below).

---

* [Techinferno - EXP GDC vs BPlus Tech Comparison](http://forum.techinferno.com/enclosures-adapters/6643-exp-gdc-beast-ares-v7-v6-discussion.html)

### Connection Method

Finally, we get to the all-important connection method. 

1. **Thunderbolt** - A Thunderbolt is a no hassle, direct PCI connection to the motherboard. It has the highest performance of any connection method.
2. **Expresscard** - An Expresscard is the second best method of PCI connection, though somewhat slower.
  * You need an Ivy/Sandy Bridge Intel CPU or better to use the Expresscard at decent performance.
3. **MiniPCIe** - If your laptop doesn't even have an Expresscard, a more inconvenient method is to use MiniPCI.
  * On the other hand, _if you want to drive two GPUs at the same time_ with your laptop, you will usually have to resort to the MiniPCIe slot. Though at that point, it's probably worth looking into desktop rigs.
4. PCI Express - A PCI to PCI adapter? Seems useless, but it does have merit for desktops that are too small to fit a giant GPU and decent ATX power supply.

## ThinkPads

### T430s i7 (Intel GPU) Thunderbolt

> **Note:** Only the T430s with a Core i7 processor, and Intel GPU has a Thunderbolt port. The Nvidia GPU version doesn't.

[T430s Thunderbolt eGPU](https://www.youtube.com/watch?v=9lThGE-1YpU)

Ivy Bridge with Thunderbolt gives you the best eGPU experience of them all. It basically runs at 93% speed.

### xx30 Series TOLUD Issue

> **Note:** Check on [TOLUD issue](http://forums.lenovo.com/t5/T400-T500-and-newer-T-series/T430-expresscard-adressing-eGPU/td-p/1349353). Apparently Lenovo staff was [on the case.](https://forums.lenovo.com/t5/X-Series-ThinkPad-Laptops/X230-expresscard-adressing-eGPU/m-p/805485/highlight/true#M39653)

[Apparently they fixed it later on,](https://forums.lenovo.com/t5/X-Series-ThinkPad-Laptops/X230-expresscard-adressing-eGPU/m-p/832735/highlight/true#M40539) so now eGPUs [work fine.](http://forums.lenovo.com/t5/X-Series-ThinkPad-Laptops/X230-X230i-amp-X230T-expresscard-adressing-eGPU/ta-p/1195341)

However, it seems to have introduced a new issue: [these laptops become unstable when more than 8GBs of RAM is installed.](https://forums.lenovo.com/t5/X-Series-ThinkPad-Laptops/X230-expresscard-adressing-eGPU/m-p/873701/highlight/true#M42214) 

It has been [escalated to the Lenovo Staff again.](https://forums.lenovo.com/t5/X-Series-ThinkPad-Laptops/Betreff-100-CPU-load-with-16GB-RAM-eGPU/td-p/1219312) Some anecdotal reports by campanella in May 2014 claim that [16GB of RAM now works with eGPU](https://forums.lenovo.com/t5/X-Series-ThinkPad-Laptops/Betreff-100-CPU-load-with-16GB-RAM-eGPU/m-p/1578324/highlight/true#M58586), but I will have to test it myself to be sure...

### W530/T430 (discrete Nvidia GPU)

Apparently the W530 can use 16GB of RAM without issue, unlike the X230. 

* [Techinferno Forum - disable internal GPU](http://forum.techinferno.com/diy-e-gpu-projects/2102-t430s-egpu.html#post26898)
* [NotebookReview Forums - W530 with 16GB ranks #1 in Expresscard eGPU Performance](http://forum.notebookreview.com/e-gpu-external-graphics-discussion/418851-diy-egpu-experiences-1055.html#post8628307)

### X230/T430 (Intel GPU)

> **Note:** The X230 has issues with more than 8gb of ram.

* [Liam Fraser - eGPU](http://www.liamfraser.co.uk/projects/egpu.html)
* [Reddit /r/Linux - eGPU Questions T430](http://www.reddit.com/r/linux/comments/286cuu/egpu_questions_xpost_rlinux_gaming/)

### T420/X220

> **Note:** Not sure if [TOLUD](http://forums.lenovo.com/t5/T400-T500-and-newer-T-series/Request-to-fix-TOLUD-in-newer-BIOS-files/td-p/466099) was ever fixed. [Here's a quick and dirty workaround.](https://forums.lenovo.com/t5/X-Series-ThinkPad-Laptops/Betreff-100-CPU-load-with-16GB-RAM-eGPU/td-p/1219312/highlight/true/page/2)

* [T420 Perfect eGPU](https://www.youtube.com/watch?v=i-PlvDuHRIQ)
* [Notebook Review - T420 eGPU](http://forum.notebookreview.com/lenovo/657122-t420-egpu.html)

## Installation Instructions

[Techradar - How to make an eGPU](http://beta.techradar.com/news/computing-components/graphics-cards/how-to-make-an-external-laptop-graphics-adaptor-915616)

[Techinferno Forums - Prepurchase FAQ](http://forum.techinferno.com/diy-e-gpu-projects/7969-pre-purchase-faq.html#firststeps)

## Sources

* [Techinferno Forums - DIY eGPU Projects, Hosted by nando](http://forum.techinferno.com/diy-e-gpu-projects/)
* [Techinferno Forums - DIY eGPU Experiences](http://forum.techinferno.com/diy-e-gpu-projects/2109-diy-egpu-experiences-%5Bversion-2-0%5D.html)
  * [Notebook Review - DIY eGPU Experiences (OLD THREAD)](http://forum.notebookreview.com/e-gpu-external-graphics-discussion/418851-diy-egpu-experiences.html)
* [Techinferno Forums - DIY eGPU Implementations](http://forum.techinferno.com/diy-e-gpu-projects/6578-implementations-hub-tb-ec-mpcie.html#post89707)
* [Techinferno Forums - FreeDOS eGPU Configurer](http://forum.techinferno.com/diy-e-gpu-projects/2123-diy-egpu-setup-1-30-a.html)