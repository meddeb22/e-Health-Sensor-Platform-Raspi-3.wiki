


This tutorial explains how to install a Raspberry Pi operating system image on an SD card. 

## I. INSTALLING OPERATING SYSTEM IMAGE :
First of all , you must download your operating systems from Raspberry Pi Website [[Download Page | https://www.raspberrypi.org/downloads/raspbian/]]

After downloading the `_zip_` file, unzip it to get the image file `_.img_` for writing to your SD card.

1.  Download the [[Win32DiskImager | http://sourceforge.net/projects/win32diskimager/]]  utility from the Sourceforge Project page as a zip file , install it and Run it as administrator.
Run as administrator.

2. Select the image file you extracted earlier.

3. Select the drive letter of the SD card in the device box. Be careful to select the correct drive; if you get the wrong one you can destroy the data on your computer's hard disk! If you are using an SD card slot in your computer and can't see the drive in the Win32DiskImager window, try using an external SD adapter.

4. Click Write and wait for the write to complete.

5. if you want to get a static IP for your Raspberry Pi you can open the cmdline.txt and paste the folliwing line a the  **END OF THE FIRST LINE** : 

 `ip=192.168.1.160:::255.255.255.0`
5. Exit the imager and eject the SD card into the raspberry Pi slot .

