## **Host System Requirements** ##

   Host machine running a GNU/Linux OS preferably Ubuntu 20.04 

   >Please ensure you have git installed in your host machine

    $ sudo apt-get install git


> Setting up the Cross Compiler Tool

* [Follow this link](https://bitbucket.org/calixtolinuxplatform/calixto-rzg2-toolchain/wiki/Home) 
> after settingup please comeback to this page to continue build the image


 > Clone the Ubuntu repository

```
$ cd /home/{USER}/                #USER -- user name of the host machine
$ mkdir calixto_workdir
$ cd calixto_workdir
$ git clone https://calixtolinuxplatform@bitbucket.org/calixtolinuxplatform/calixto-rzg2-ubuntu.git
$ cd calixto-rzg2-ubuntu
```

> Clone the Linux Source Repository

```
$ git clone https://calixtolinuxplatform@bitbucket.org/calixtolinuxplatform/calixto-rzg2-linux.git
$ cd calixto-rzg2-linux
$ git checkout 5.10.131

```

> Copy configuration and device tree files [Check SOM's DDR configuration and select config directory]

```
$ cp ../linux-5.10.131_configs/versa/{DDR}/rzg2l_calixto_default_defconfig arch/arm64/configs/    #DDR values are 1GB, 2GB
$ cp ../linux-5.10.131_configs/versa/{DDR}/rzg2l-calixto-versa-linux.dts arch/arm64/boot/dts/renesas
```

  > Download and copy the Ubuntu filesystem to image directory [Check SOM's DDR configuration and select image directory]

* [Ubuntu 20.04](https://drive.google.com/file/d/1QkT09ZHvBsnTaiQsGv9ffsPF4Xs-b-ht/view?usp=drive_link)

```
$ cd ../calixto-image/versa/{DDR}/           #DDR values are 1GB,2GB
$ cp /home/{USER}/Downloads/rootfs.tar ./       #USER -- user name of the host machine

```

## **Compiling the Linux Kernel** ##

> Enter into Linux Kernel directory

```
$ cd ../../../calixto-rzg2-linux

```

> Setting Up ToolChain for Building Kernel

default path = /opt/poky/3.1.17
```
$ source TOOLCHAIN_INSTALLED_PATH/poky/3.1.17/environment-setup-aarch64-poky-linux
```

>Setting up the Kernel configuration for first time

```
$ make distclean
$ make rzg2l_calixto_default_defconfig 
```

>Compiling Kernel Source, Device tree and Kernel modules

```
If any Configuration to be add in Kernel follow the below command
------------------------------------------------------------------
$ make menuconfig

Compile the Kernel
---------------------
$ make

Compile the Kernel modules
---------------------------
$ make modules

```


## **SD Card preperation** ##

 > Insert SD card to Host and run sd card preperation script. (SD Card size should be 4GB minimum)

```
$ cd ../calixto-images/versa/{DDR}/               #DDR values are 1GB,2GB
$ chmod +x create-sdcard-boot.sh
$ ./create-sdcard-boot.sh

Follow the instruction in Script. 

```

 > Copy Kernel image and Device tree binary files to SD card

```
Remove SD card and Re-insert again

$ cd ../../../calixto-rzg2-linux/
$ cp arch/arm64/boot/Image.gz /media/{USER}/rootfs/boot/                             #USER -- user name of the host machine
$ cp arch/arm64/boot/dts/renesas/rzg2l-calixto-versa-linux.dtb /media/{USER}/rootfs/boot        
```

 > Install Kernel modules

```
$ make modules_install INSTALL_MOD_PATH=/media/{USER}/rootfs             #USER -- user name of the host machine
```

## **Board power up and booting** ##

   > Insert SD card on SD card connector 

   > Connect 12V DC power supply to J1 connector

```
Login details
-----------------------------------
Root Username : root 
Root Password : root 

Default Username : calixto_admin
Default Password : calixto123
```
   > Connect USB cable on serial interface J12

```
Uart settings
-----------------------------------
Baud rate : 115200
Data bits : 8
parity    : None
Stop bits : 1
```