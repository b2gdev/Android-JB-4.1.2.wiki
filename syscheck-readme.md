### Change log

**v1.7**
* Added support to apply both user and eng OTAs
* Added tty1sh and enabled console display on video output
* Enabled PCM OSS driver
* brltty updates
* Added otaApply script
* Added support to mount sdcard's 3rd partition to /storage/sdcard3/ 

**v1.6**
* Device serial number is printed at the beginning of syscheck
* Updated destructive and non-destructive NAND tests

**v1.5**
* Better partition tests
* Supports Filesystem release v4.3.5 and newer

**v1.3**
* Added MSP430, camera & Flasher tests
* Supports Filesystem release v4.3.3 and newer

**V1.2**
* Fixed issues with USB hub test

**V1.1**
* Added NAND integrity tests

**v1.0**
* Initial release

### Deployment instructions
* Unzip “syscheck-v1.7.zip” archive [link](https://github.com/b2gdev/Android-JB-4.1.2/releases/tag/syscheck-v1.6)
* Use the included mkmmc-android.sh to flash the contents of the archive to a SD card.
    * Replace "/dev/sdx" to point to your sdcard
    * Run the command
````
./mkmmc-android.sh /dev/sdx syscheck
````
* Insert the SD card to a b2g RevC device and boot the device
* A special boot environment will get loaded from the SD card no matter what is on the NAND
* You will observe the normal boot sequence of beeps and Braille display refreshes, but with no video output
* When the Braille display is clear, access the shell via the serial port or via “adb shell” through the OTG port
* Note: If you are using minicom to open the serial port, launch minicom with the “-c on” argument

### Available tests
* On the shell type “syscheck” to run the diagnosis tool.
* On the shell type “non_destructive_nandtest” to run a non-destructive NAND read only test. This test is light weight and can be used to check for major errors in the NAND.
* On the shell type “destructive_nandtest” to run a destructive yet thorough NAND read & write test. This test will take several minutes to execute and and can be used to evaluate the integrity of the data retention capability of the NAND chip. Note that this will overwrite all data on the NAND.