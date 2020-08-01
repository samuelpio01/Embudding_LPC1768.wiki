# Installing and Setting up ARM Toolchain 

There are 2 ways of installing ARM GCC on Linux based systems (Ubuntu as an example):
	
1.	Direct install from apt repository
2.	Install via the downloaded tar file	
	
		
## 1.	Direct install from apt repository

* Open terminal 
* "sudo apt install gcc-arm-none-eabi" or "sudo apt-get install gcc-arm-none-eabi"
* Check ARM version:	arm-none-eabi-gcc --version     -> You will get the existing arm toolchain version installed on your system


## 2.	Install by manually downloading ARM toolchain from website
	
* Open Website: https://developer.arm.com/tools-and-software/open-source-software/developer-tools/gnu-toolchain/gnu-rm/downloads
* Download the latest Toolchain. It will be a zipped file (tar file )
* Extract tar file in /opt directory (tar xvfj filename.tar.bz2)
* Now we need to set the default ARM toolchain path
* Open bashrc file and add the path into it PATH=$PATH:$/opt/gcc-arm-none-eabi-9-2020-q2-update/bin
* Save the file and close
* Check ARM version:	arm-none-eabi-gcc --version   -> You will get the existing arm toolchain version installed/downloaded on your system

***

# Setting up Serial converter with Ubuntu

* Go to Superuser mode and do the following
* https://www.youtube.com/watch?v=DXgvaibDJzo

## Flashing code with Serial Adaptor using lpc21isp module *

* Install lpc21isp module into your system. (sudo apt install lpc21isp)
* lpc21isp -control -bin ./filename.bin /dev/ttyUSB0 38400 12000
* https://www.youtube.com/watch?v=5TQLv97_bz0  -> Can be used as reference

NOTE: To automate the flashing/downloading of code into the target we have integrated this command into the makefile