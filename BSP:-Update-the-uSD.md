## Updating the BSP on the MicroSD / uSD 5.4

1. Go to the directory the image components are deployed to:  
`cd [yocto dir]/build/tmp/deploy/images/imx8mq-itx-p-c444/`  

2. Ensure there aren't any partitions mounted from the uSD:   
`sudo umount /dev/[uSD device name]*`  

2. Make sure bmap-tools is installed:   
`sudo apt-get install bmap-tools`  

4. Copy the image on using bmap:   
`sudo bmaptool copy --bmap winsys-image-demo-imx8mq-itx-p-c444.wic.bmap winsys-image-demo-imx8mq-itx-p-c444.wic.bz2 /dev/[uSD device name]`  
  

