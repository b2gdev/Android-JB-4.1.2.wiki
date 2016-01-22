## For debug builds

* Make sure the b2g device is running v4.3.3 or newer
* Setup ADB in a host Linux machine [link](https://github.com/b2gdev/Android-JB-4.1.2/wiki/Using-ADB-on-the-b2g)
* Boot the b2g device into recovery console
* Connect b2g to host PC via USB
* Download set_serial tools: [link](https://drive.google.com/file/d/0B-vV81AxHSyfSURDNE1GUlZaZWs/view?usp=sharing)
* Extract tar and run the set_serial.sh script as `$./set_serial.sh [serial_number]`. eg. `$./set_serial.sh 345678`
  * Serial number must be an integer value less than 4294967295 (32bit unsigned)
  * Serial number must be specified in base 10 

