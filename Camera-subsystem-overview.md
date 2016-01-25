B2G revC contains a camera module (CM8305) manufactured by TRULY OPTO-ELECTRONICS. This module is embedded with image sensor (ov5640) manufactured by Omni-Vision. The objective of this document is to brief an idea about the camera subsystem in order to make further developments easier.

#### Hardware connections of the camera
![](https://github.com/b2gdev/Android-JB-4.1.2/wiki/ResourcesCamDoc/Pics/HardwareConnections.png)

#### Camera capabilities
* VGA size streaming
* 5M (2592 x 1944) capture
* Preview frame rate - 15fps
* Flash modes - Auto, On, Off, Torch
* Focus modes - Continuous picture, Infinity focus
* White balance - Auto
* Scene mode - Auto

#### Software implementation
Software implementations are found in the links given below

* Kernel
   * V4L2 based driver - kernel/drivers/media/video/ov5640.c
   * Board definitions - kernel/arch/arm/mach-omap2/board-omap3beagle.c, kernel/arch/arm/mach-omap2/board-omap3beagle-camera.c
* Services
   * HAL layer -  hardware/ti/omap3/camera/
   * media-ctl -  hardware/ti/media-ctl/
* App - packages/apps/Camera/
* Flasher -  kernel/drivers/misc/lm3553

media-ctl and yavta were used as helping tools in the development process. media-ctl source is included in the repository.

yavta source :- http://git.ideasonboard.org/?p=yavta.git;a=summary

Instructions :- https://github.com/fastr/yavta

#### Changes done

* CONFIG_VIDEO_OV5640 added to build defconfig
* Discard the first two frames and get the third frame for capturing
* Capture gain and exposure (shutter) is calculated and set by ov5640.c
* Picture size (VGA or 5M) is set using camera device opened purpose (PREVIEW_PURPOSE, CAPTURE_PURPOSE)
* LM3553 flasher driver integrated as a kernel module
* Flasher default parameters are set to be compatible with the sensor. Default parameters are not changed
* New commands V4L2_CID_AUTO_FOCUS_START, V4L2_CID_AUTO_FOCUS_STOP added to V4L2_CID_CAMERA_CLASS to handle auto focus
* V4L2_CID_FLASH_STROBE, V4L2_CID_FLASH_STROBE_STOP handles flasher on and off.
* V4L2_OV5640_FLASHER_MODE handles flasher on, off, auto and torch modes
* If flasher mode is V4L2_OV5640_FLASHER_TORCH, torch on command is sent to LM3553
* V4L2_OV5640_GET_PREVIEW_PARAMS added to acquire preview parameters from the sensor
* Indicator control bar added to camera interface

#### References
* V4L2 - http://linuxtv.org/downloads/v4l-dvb-apis/index.html, https://www.kernel.org/doc/Documentation/video4linux/
* Camera HAL - https://source.android.com/devices/camera/
* http://omappedia.org/wiki/Camera-ISP_Driver
* http://www.compulab.co.il/workspace/mediawiki/index.php5/CM-T3730:_Linux:_Camera
* https://newcircle.com/s/post/1268/exposing_the_android_camera_app
* http://processors.wiki.ti.com/index.php/TI-Android-GingerBread-2.3.4-DevKit-2.1_PortingGuides#Camera
* http://processors.wiki.ti.com/index.php/Camera_Users_Guide