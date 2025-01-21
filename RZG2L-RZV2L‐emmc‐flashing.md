## eMMC Flashing Procedure

> **Connect the SD card to the host machine and create a tar file of the rootfs partition**

    sudo -s 
> 
    cd /media/${USER}/rootfs/ 
> 
    tar -cvf rootfs.tar ./*
>
    mv rootfs.tar etc/

> **Unmount the SD card from the host machine**  
 
    cd
>
    umount /media/${USER}/rootfs

> **Insert the SD card into the target board, boot the board, and log in as a sudo user.**  
 
    sudo -s
      
> **Erase partition table** 
    
    export DISK=/dev/mmcblk0
>
    dd if=/dev/zero of=${DISK} bs=1M count=10 

> **Create partition layout**

    sfdisk ${DISK} <<-__EOF__
    1M,,L,*
    __EOF__

> **Format and mount rootfs partition** 
    
    mkfs.ext4 -L rootfs ${DISK}p1
>
    mount /dev/mmcblk0p1 /mnt

> **Transfer rootfs to eMMC** 
    
    cd /etc
>
    tar xfvp rootfs.tar -C /mnt

> **unmount Partitions** 
    
    umount /mnt

>[!Note]
>
>After successfully completing the steps, remove the SD card and reboot the board.
>Writing to eMMC is a critical and sensitive task. Make sure there are no interruptions during the entire process. 
