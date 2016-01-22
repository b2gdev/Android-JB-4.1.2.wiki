## Automatic over the internet updates for v4.3.2 and above

Use the "b2g update" tool under "Settings->About tablet"

## Manual update method 1
* Copy the update zip to a FAT formatted SD card
* Boot into recovery mode
  * To boot in to recovery use one of the following methods
    * press volume down on bootup
    * on shell (adb or serial) type `"$ reboot recovery"`
    * on u-boot shell type "run recoverycmd"
    * Via b2g-ui's maintenance mode - http://brltty.com/archive/B2G/b2g_ui.html#booting-into-recovery-mode 
* Insert SD card
* From the recovery menu, select apply update from SD card and follow the directions

## Manual update method 2

###If on Ubuntu host PC
  * Download "apply_ota_update.sh" script (https://drive.google.com/open?id=0B-vV81AxHSyfSnBlZFV0RmlBTjQ)
  * Add ADB rule to Udev
```
 # Create rules file
touch /etc/udev/rules.d/51-android.rules
chmod a+wr /etc/udev/rules.d/51-android.rules

 # Add the following text to the created file
SUBSYSTEM=="usb", SYSFS{idVendor}=="18d1", MODE="0666"
SUBSYSTEM=="usb", SYSFS{idVendor}=="0451", MODE="0666"

 # Restart Udev
sudo service udev restart
```
  * Install the following packages
```
  sudo apt-get install android-tools-adb
  sudo apt-get install realpath
```
  * Plug the b2g to the PC
  * Run the downloaded apply_ota_update.sh script with the path to the OTA package as an input parameter
```
  e.g. ./apply_ota_update.sh ./update_v4.2.2.zip
```
  
###If on Windows host PC
  * Download "apply_ota_update.bat" script (https://drive.google.com/open?id=0B-vV81AxHSyfM3RIYnJDMFJkV28)
  * Install adb driver for b2g following the instructions at: https://github.com/b2gdev/Android-JB-4.1.2/wiki/Using-ADB-on-the-b2g 
  * Install adb : http://forum.xda-developers.com/showthread.php?p=48915118#post48915118
    * DON'T install the included Google drivers
  * Modify your PATH variable to include the folder where ADB was installed to (by default, it's C:\Program Files (x86)\Minimal ADB and Fastboot\)
http://www.howtogeek.com/118594/how-to-edit-your-system-path-for-easy-command-line-access/
  * Run the downloaded apply_ota_update.bat script with the path to the OTA package as an input parameter
```
  e.g. apply_ota_update.bat update_v4.2.2.zip
```

####Note: 
* The debug output of the last OTA update process can be found in the /cache/recovery folder after exiting from recovery
* OTA update may wipe user data. Please refer the OTA's' readme if this is a concern