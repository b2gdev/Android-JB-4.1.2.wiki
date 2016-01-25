B2G revC contains camera module -CM8305 manufactured by TRULY OPTO-ELECTRONICS. This module is embedded with Omnivision -ov5640 image sensor.

#### Hardware connections of the camera


#### Software implementation
Software implementation are found in the links given below

* Kernel
* V4L2 based driver - kernel/drivers/media/video/ov5640.c
* Board definitions - kernel/arch/arm/mach-omap2/board-omap3beagle-camera.c

Services
* HAL layer -  hardware/ti/omap3/camera/
* media-ctl -  hardware/ti/media-ctl/

App - packages/apps/Camera/

Flasher -  kernel/drivers/misc/lm3553