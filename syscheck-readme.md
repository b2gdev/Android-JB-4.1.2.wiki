### Change log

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
* Unzip “syscheck v1.5.zip” archive [link](https://drive.google.com/drive/folders/0B-vV81AxHSyffkRkRnBSc19PamVMSjNHLUdlQ3pJY1dfaXlLaG1lMDhNTWhVMlA2S0MtZms)
* Use the included mkmmc-android.sh to flash the contents of the archive to a SD card. (Check the README for the command to run )
* Insert the SD card to a b2g RevC device and boot the device
* A special boot environment will get loaded from the SD card no matter what is on the NAND
* You will observe the normal boot sequence of beeps and Braille display refreshes, but with no video output
* When the Braille display is clear, access the shell via the serial port or via “adb shell” through the OTG port
* Note: If you are using minicom to open the serial port, launch minicom with the “-c on” argument

### Available tests
* On the shell type “syscheck” to run the diagnosis tool.
* On the shell type “non_destructive_nandtest” to run a non-destructive NAND read only test. This test is light weight and can be used to check for major errors in the NAND. Note that the x-loader must NOT be flashed to the NAND for this test to correctly execute.
* On the shell type “destructive_nandtest” to run a destructive yet thorough NAND read & write test. This test will take several minutes to execute and and can be used to evaluate the integrity of the data retention capability of the NAND chip. Note that this will overwrite all data on the NAND.
