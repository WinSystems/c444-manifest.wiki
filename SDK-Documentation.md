# SDK Documentation

## Background 
The SDK (Software Development Kit) is a bundle of tools, libraries, and drivers which are used to support development and deployment of applications on the ITX-P-C444 product. 

Yocto can build an SDK for the target platform, allowing developers to build and deploy applications, uboot, and the kernel remotely. The SDK is built automatically with every image build (ex: fsl-image-validation-imx). Here are the steps for setting it up on a development machine.

SDK Setup

# Build SDK with Yocto / bitbake
1. Build target image in Yocto:  
`bitbake fsl-image-validation-imx`

2. From the `build` directory in yocto, change directories to the sdk directory:    
`cd tmp/deploy/sdk`

3. Run the file ending in .sh in the directory that was opened in the previous step:    
`./fsl-imx-ipk-xwayland-glibc-x86_64-meta-toolchain-qt5-aarch64-toolchain-4.14-sumo.sh`

4. It will prompt for a directory to be installed to. By default it gets installed under `/opt/`

5. Once it has finished installing you can run the following to set up your environment:   
`source /opt/fsl-imx-ipk-xwayland/4.14-sumo/environment-setup-aarch64-poky-linux`  
(path may be different depending on installation directory selected in step 4)

6	After that run the following: unset LDFLAGS
From there you should be good to build for your target from your development machine. You will have to run steps 5 and 6 every time you open a new terminal that you would like to build for the target in. You can use tools like scp and ssh to send files over the network to your target and run commands.

Building Linux on a Development Machine
The kernel and device tree can be rebuilt using the SDK. The source can be cloned from the WinSystems GitHub like so:
git clone https://github.com/WinSystems/linux-imx8m.git

After it is done cloning, cd into the folder it pulls down.
Here are some steps for building and modifying your own kernel.

Setup config file for building kernel:
make defconfig
From this point the drivers built can be modified by editing the .config file in this folder.

Build the kernel:
make Image -j[Number of threads available on build machine]

Build the device tree:
make dtbs
The path to the device tree source is arch/arm64/boot/dts/freescale/fsl-imx8mq-picoitx.dts if changes are desired.

Build kernel modules:
make modules

Copy all kernel modules to a folder:
export INSTALL_MOD_PATH=[insert path to destination folder for modules]
make modules_install

Copy the new kernel to a target (make sure target is on same network as build machine):
scp ./arch/arm64/boot/Image root@[ip of target]:/run/media/mmcblk0p1
May not be root if you set up a user account. Also may not be mmcblk0p1 if you aren’t booting from the eMMC
Copy the new device tree
scp ./arch/arm64/boot/dts/freescale/fsl-imx8mq-picoitx.dts root@[ip of target]:/run/media/mmcblk0p1
May not be root if you set up a user account. Also may not be mmcblk0p1 if you aren’t booting from the eMMC

Any of the make steps can be accelerated by using more threads. Add the argument -j[number of threads].
Example command for building the kernel on a machine with 16 threads available
make -j16 Image


Paths of files you might be interested in editing

include/configs/imx8mq_evk.h - Select drivers to build in, modify default environment variables and 					  settings

board/freescale/imx8mq_evk/imx8mq_evk.c - Startup of u-boot once memory has been initialized


