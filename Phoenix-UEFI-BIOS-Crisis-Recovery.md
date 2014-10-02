## Phoenix UEFI BIOS Crisis Recovery

An interruption during a BIOS flash procedure (e.g. a power outage) can corrupt 
the BIOS code, which will cause the system to go into an unbootable state. You 
need to access and execute the boot block program to reboot the computer and 
recover the regular BIOS code. 

> **Caution**  
> Observe the following when performing a BIOS recovery:  
> * Make sure the battery pack is installed to the system and that 
the computer is connected to a UPS unit during the BIOS 
recovery and BIOS flash procedures. 
> * The BIOS crisis recovery disk should be prepared in a computer 
running the Windows XP or Windows Vista OS. 

### Creating the Crisis Recovery disk

To create the Crisis Recovery disk: 

1. Prepare a removable USB storage device with a capacity size greater than 
10 MB. 
  * Note that all data on the USB storage device will be cleared during the 
creation of the crisis disk.

2. Set up a computer running the Windows XP or Windows Vista OS and plug 
in the USB storage device into an available USB port.

3. Use the text editor to create a file named startup.nsh with the following 
contents. (where `JV40009j.fd` is the new BIOS image file)

        fs0:
        PFlash.efi/bb1/silent/sv/sd JV40009j.fd

4. Copy the `startup.nsh` file and the following folder and files to the USB storage device. 
  – EFI folder
  – BIOS.cap 
  – PFlash.efi
  – CrisisRecovery.efi
  – BIOS image file 

5. Eject and reconnect the USB storage device, and make sure the files are 
saved to the device. 

### Performing a BIOS recovery

To perform a BIOS recovery: 

1. Shut down the BIOS failed-computer. 
2. Connect the USB storage device containing the Crisis Recovery disk files 
to the failed computer.
3. Press and hold the `Fn + Esc` keys (this is the BIOS recovery hotkey), then 
press the power button.
  * The BIOS recovery process begins. When the process is complete the 
computer will automatically reboot. 
4 Disconnect the USB storage device from the computer.
5 Perform a BIOS flash procedure to update the BIOS firmware.

### Running the Flash utility:

To run the Flash utility: 

1. Rename the BIOS file as `XXXXXXX.FD`.
2. Copy the `XXXXXXX.FD` file to a bootable USB device containing the Crisis 
Recovery disk files.
3. Turn off the computer.
4. Insert the USB device containing the renamed BIOS file and the Crisis 
Recovery disk files to any USB port.
5. Press and hold the `Fn + Esc` keys (this is the BIOS recovery hotkey), then 
press the power button.
6. Release the `Fn+Esc` keys after POST.

### Sources

* [MyDigitalLife.info - Phoenix Winflash Recovery for UEFI Systems](http://forums.mydigitallife.info/threads/529-Bios-Tools/page22?p=431531&viewfull=1#post431531) - However, TTFA warns that the needed files are not yet available on the net.
  * [Packard Bell - EasyNote NS11HR SERVICE GUIDE](ftp://ftp.packardbell.com/pub/itemnr/CS264B00/SG_ENNS11HR.pdf) - Check Page 34 (Page 28 in internal numbering) for instructions on creating the Phoenix BIOS recovery flash drive.
  * [Acer Aspire 4350 Service Manual - UEFI BIOS Crisis Recovery](http://www.manualslib.com/manual/232524/Acer-Aspire-4350.html?page=105)