## Updating the BSP on the eMMC

1. Make a folder to work out of.  
`mkdir ~/progemmc`  
`cd ~/progemmc`

2. Download and set up the uuu tool  
`cd ~/yocto_setup git clone https://github.com/NXPmicro/mfgtools.git`
`cd mfgtools`  
`sudo apt-get install libusb-1.0-0-dev libzip-dev libbz2-dev pkg-config`  
`cmake .`  
`make`

3. Set the switches on the C444 for programming. Set switch 1 to off and switch 2 to on.

4. Copy the files needed to flash from the build directory, unzip the rootfs, and flash the eMMC  
`cd ~/winYocto/build/tmp/deploy/images/imx8mqpicoitx/`  
`cp imx-boot-imx8mqpicoitx-sd.bin-flash_evk ~/progemmc/.`  
`cp fsl-image-validation-imx-imx8mqpicoitx-[date code].rootfs.sdcard.bz2 ~/progemmc/.`  
`cd ~/progemmc`  
`bunzip2 -dk -f ./fsl-image-validation-imx-imx8mqpicoitx-[date code].rootfs.sdcard.bz2`  
`cd ~/yocto_setup/mfgtools/uuu`  
`./uuu -b emmc_all ~/progemmc/imx-boot-imx8mqpicoitx-sd.bin-flash_evk \`  
`~/progemmc/fsl-image-validation-imx-imx8mqpicoitx-[date code].rootfs.sdcard`
