## 1. Host System Requirements

> **Ensuring the git installed in host machine**  
 
    sudo apt-get install git
      
> **Create work directory** 
    
    mkdir calixto_workdir && cd calixto_workdir  

> **Clone Prebuild binaries from repository**

    git clone https://github.com/eaglelinuxplatform/calixto-rz-ubuntu.git 
>
    cd calixto-rz-ubuntu

> **Download the required Ubuntu Filesystem**
   
* [Ubuntu_20.04](https://drive.google.com/file/d/1JWEGa6vcu7VXB-jmekLAfvkQXWzW3cYr/view?usp=sharing)

> **Copy the Filesystem file to Target Image folder**

>[!Note]
>
>Select the required `TARGET-IMAGE` variable from the table and use it in the following commands. 

   | `TARGET-IMAGE` | Target |
   | :--- | :--- | 
   | rzg2l-versa1GB | RZG2L-VERSA-SOM, 1GB RAM  |
   | rzg2l-versa2GB | RZG2L-VERSA-SOM, 2GB RAM  |
   | rzg2l-optima1GB | RZG2L-OPTIMA-SOM, 1GB RAM  |
   | rzg2l-optima2GB | RZG2L-OPTIMA-SOM, 2GB RAM  |
   | rzv2l-versa1GB | RZV2L-VERSA-SOM, 1GB RAM  |
   | rzv2l-versa2GB | RZV2L-VERSA-SOM, 2GB RAM  |
   | rzv2l-optima1GB | RZV2L-OPTIMA-SOM, 1GB RAM  |
   | rzv2l-optima2GB | RZV2L-OPTIMA-SOM, 2GB RAM  |

    cp /home/${USER}/Downloads/rootfs.tar calixto-images/{TARGET-IMAGE}

> **Copy the Filesystem file to Target Image folder**

    cp scripts/create-sdcard-boot.sh calixto-images/{TARGET-IMAGE}


## 2. SD Card Preparation

>[!Note]
>
>SD Card size should be 4GB minimum. 

> **Insert SD card to Host machine and run SD card preparation script**

    cd calixto-images/{TARGET-IMAGE}         
>
    ./create-sdcard-boot.sh

## 2. Board power-up and Booting

> **Insert SD card on SD card connector and connect 12V DC power supply to J1 connector**
>
> Login Details - Serial 
  >
  > > | `Username` | `Password` |
  > > | :--- | :--- | 
  > > | calixto_admin | calixto123  |
  > >
  > > | `Parameter` | `Value` |
  > > | :--- | :--- | 
  > > | `Baud rate` | 115200  |
  > > | `Data bits` | 8  |
  > > | `Parity` | None  |
  > > | `Stop bits` | 1  |
  > >
> Login Details - SSH 
  >
  > > | `Username` | `Password` |
  > > | :--- | :--- | 
  > > | calixto_admin | calixto123  |
  > >
  > > Domain name: calixto-ubuntu.local
