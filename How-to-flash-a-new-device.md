
* Flash the MSP430 with the latest firmware
* Setup syscheck v1.6 SD card: [link](https://github.com/b2gdev/Android-JB-4.1.2/releases/tag/syscheck-v1.6)
* Copy the lastest "user" NandFS files ([v4.4.2 NandFS_usr](https://github.com/b2gdev/Android-JB-4.1.2/releases/download/v4.4.2/NandFS_v4.4.2_usr.zip)) of the Android filesystem into the SD card's 3rd partition ("data")
* Connect a serial console of the b2g to a PC
* Insert SD card and boot device
* Interrupt the boot process at the u-boot prompt via the serial console
* Run the following commands
  * Pay attention to any errors that might print
  * Fix the cause of the errors and repeat this step till no errors are shown
```
nand erase
mmc init
run cpall
```
* Reset and reboot the device, with the SD card still inserted
* Boot in to the special syscheck recovery environment
* Run `format_emmc` from the console
* Run `setup_3g_audio`
* Set the 10 character device serial number with the command `fw_setenv serial [number]` e.g `fw_setenv serial 1234567890`
* Optionally: run `syscheck` to make sure that all the hardware are visible to the operating system
* Reset device