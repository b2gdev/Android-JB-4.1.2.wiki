* Checkout the syscheck branch
* Load the bootable SD card kernel config
```
make -C kernel/ ARCH=arm CROSS_COMPILE=arm-eabi- omap3_tcbin_android_sdcard_defconfig
```
* Build u-boot, filesystem & kernel (clean build if needed)
```
make -C u-boot/ CROSS_COMPILE=arm-eabi-
make TARGET_PRODUCT=beagleboard OMAPES=5.x -j8
make -C kernel/ ARCH=arm CROSS_COMPILE=arm-eabi- modules
make -C kernel/ ARCH=arm CROSS_COMPILE=arm-eabi- uImage -j8
```
* Copy x-loader, u-boot and kernel to ./image_folder
```
cp x-loader/MLO image_folder/Boot_Images/
cp u-boot/u-boot.bin image_folder/Boot_Images/
cp kernel/arch/arm/boot/uImage image_folder/Boot_Images/
```
* Create Filesystem folder inside the image_folder (If not available)
```
mkdir image_folder/Filesystem
```
* Create SD card filesystem
```
cd tcbin_misc/syscheck
./syscheck_fs_build.sh
```
* Flash SD card
  * Replace "/dev/sdx" to point to your sdcard 
```
cd [path to android source]/image_folder
./mkmmc-android.sh /dev/sdx syscheck 
```