
* Flash the MSP430 with the latest firmware
* Setup syscheck v1.3 SD card
* Copy the NandFS files of the Android filesystem into the SD card's 3rd partition ("data")
* Connect a serial console of the b2g to a PC
* Insert SD card and boot device
* Interrupt the boot process at the u-boot prompt via the serial console
* Run the following commands
```
nand erase
mmc init
run cpall
```
  * Pay attention to any errors that might print
  * Fix the cause of the errors and repeat this step till no errors are shown
* Reset and reboot the device, with the SD card still inserted
* Boot
