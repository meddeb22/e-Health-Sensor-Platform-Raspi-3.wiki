


In this tutorial I will explain how to work with e-Health Sensor Platform V2.0 .


## I. INTRODUCTION : 

The e-Health Sensor Shield V2.0 allows Raspberry Pi users to perform biometric and medical applications where body monitoring is needed by using 10 different sensors:
 pulse
 - Oxygen in blood (SPO2)
 - Airflow (breathing) 
 - Body temperature
 - Electrocardiogram (ECG)
 - Glucometer
 - Galvanic skin response (GSR - sweating)
 - Blood pressure (sphygmomanometer)
 - Patient position (accelerometer)
 - Muscle/eletromyography sensor (EMG) . 




## II . HOW TO PLUG THE E-HEALTH SHIELD OVER THE RASPBERRY PI 
 

![](https://www.cooking-hacks.com/media/cooking/images/documentation/e_health_v2/montaje1_small.png)


![](https://www.cooking-hacks.com/media/cooking/images/documentation/e_health_v2/e_health_over_raspberry_Pi_small.png)

III . RUNNING THE RASPBERRY PI 3 : 

Before running the raspberry pi , you should make sure that bridge and raspi are on the right place . 

## 1. update your OS by typing : 

`sudo apt-get update`

## 2. upgrade it the a newest version "this command maybe take a few minutes " : 

`sudo apt-get upgrade' 
 
## 3. Update your raspberry frameware  :
 
`sudo raspi-update `

## 4. Download The ArduPi Library :

`wget http://www.cooking-hacks.com/media/cooking/images/documentation/raspberry_arduino_shield/raspberrypi2.zip && unzip raspberrypi2.zip && cd cooking/arduPi && chmod +x install_arduPi && ./install_arduPi && rm install_arduPi && cd ../.. `
 
## 5. Enable All The Interfaces : 
Open the file /boot/config.txt 
         
        sudo nano /boot/config.txt

Add the following lines to the file:

      enable_uart=1
      dtparam=spi=on
      dtparam=i2c_arm=on
      dtoverlay=pi3-miniuart-bt
      enable_uart=1
      dtparam=spi=on
      dtparam=i2c_arm=on  
Press CTRL+X to exit and save the file.

##6- Reboot 

      sudo reboot

##7-Open the file /boot/cmdline.txt:

      sudo nano /boot/cmdline.txt
##8-This file may contains something like this : 

      dwc_otg.lpm_enable=0 console=ttyAMA0,115200 console=tty1 root=/dev/mmcblk0p2 rootfstype=ext4 elevator=deadline rootwait

##9-Remove the parameters that reference the UART serial port (ttyAMA0):
      dwc_otg.lpm_enable=0  console=tty1 root=/dev/mmcblk0p2 rootfstype=ext4 elevator=deadline rootwait ip=192.168.1.160:::255.255.255.0
