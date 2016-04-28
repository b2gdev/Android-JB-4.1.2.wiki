## On The b2g
* Enable ADB via the developer options in settings

## On Host PC
### Linux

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
  * Install the following package
```
  sudo apt-get install android-tools-adb
```

### Windows 8.1

#### Driver installation 

* Download the latest Google ADB drivers http://developer.android.com/sdk/win-usb.html 
* Edit (or create and then edit if it doesn't already exist) file in `%USERPROFILE%\.android\adb_usb.ini`
* Add the following line to the end of the file
```
0x18D1
```
* Open the android_winusb.inf file contained in the driver package
* Add the following lines under `[Google.NTx86]` or `[Google.NTamd64]` (depending on your host PC) to match the b2g's USB product ids
```
;b2g
%SingleAdbInterface%        = USB_Install, USB\VID_18D1&PID_9018
%CompositeAdbInterface%     = USB_Install, USB\VID_18D1&PID_9018&MI_01
%CompositeAdbInterface%     = USB_Install, USB\VID_18D1&PID_9018&MI_02
```
* Disable Windows driver signature verification following the instructions described below
http://www.howtogeek.com/167723/how-to-disable-driver-signature-verification-on-64-bit-windows-8.1-so-that-you-can-install-unsigned-drivers/
* Then connect the b2g device to the PC and find the b2g device in "Device Manager"
* Select "update driver"-> "manually pick from list" -> "have disk"-> browse to the modified "android_winusb.inf" and select ADB

Reference: [link](http://stackoverflow.com/questions/9709263/google-android-usb-driver-and-adb)

#### Installing ADB tools

* Install adb : http://forum.xda-developers.com/showthread.php?p=48915118#post48915118
    * DON'T install the included Google drivers
  * Modify your PATH variable to include the folder where ADB was installed to (by default, it's C:\Program Files (x86)\Minimal ADB and Fastboot\)
http://www.howtogeek.com/118594/how-to-edit-your-system-path-for-easy-command-line-access/