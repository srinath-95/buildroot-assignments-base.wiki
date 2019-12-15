# Devices

## I2C

### Enable I2C using post_image.sh
 Include the post_image.sh script in the base_external and add the below code snippet to the post-image.sh inside the case 
 structure. 
  ![](https://github.com/srinath-95/buildroot-assignments-base/blob/master/images/1.jpg)

 Since the post-image.sh is present in the base_external directory, we need to include them in the menuconfig as 
 customized script, shown as below
 Got to buildroot folder -> make menuconfig -> System configuration and add the below
  
 ![](https://github.com/srinath-95/buildroot-assignments-base/blob/master/images/2.jpg)
 Adding the above and running build.sh will change the file in /output/images/rpi-firmware/config.txt to include 
 dtparam=i2c_arm=on
 Check the change in this file after running build.sh, this will make sure that i2c driver is included in /dev.

### Enable I2C using overlay:

 We are going to configure the I2C module as a overlay, where we copy the rpi-firmware folder from buildroot/package and 
 add it as a overlay. Change the contig.txt to include dtparam=i2c_arm=on
 and run build.sh. 
 You should see the change in /output/images/rpi-firmware/config.txt which would include dtparam=i2c_arm=on.
 If you can see the above change in config.txt then try copying the config.txt to base_external ( with 
 dtparam=i2c_arm=on), 
 and build

## SPI

### Enable SPI using post-image.sh
 Include the post_image.sh script in the base_external and add the below code snippet to the post-image.sh inside the case  
 structure. 
 
 ![](https://github.com/srinath-95/buildroot-assignments-base/blob/master/images/3.jpg)
 Since the post-image.sh is present in the base_external directory, we need to include them in the menuconfig as 
 customized script, shown as below
 Go to buildroot folder -> make menuconfig -> System configuration and add the below
  
  ![](https://github.com/srinath-95/buildroot-assignments-base/blob/master/images/4.jpg)
 Adding the above and running build.sh will change the file in /output/images/rpi-firmware/config.txt to include 
 dtparam=spi=on
 Check the change in this file after running build.sh, this will make sure that SPI driver is included in /dev.

### Enable SPI using overlay:

 We are going to configure the SPI module as a overlay, where we copy the rpi-firmware folder from buildroot/package and 
 add it as a overlay. Change the contig.txt to include dtparam=spi=on and run build.sh. 
 You should see the change in /output/images/rpi-firmware/config.txt which would include dtparam=spi=on.
 If you can see the above change in config.txt then try copying the config.txt to base_external ( with dtparam=spi=on), 
 and build




