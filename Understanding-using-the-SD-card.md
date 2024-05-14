# This document will outline:  

* The requirements for the SD card. 
* File/Folder structure of the files in it. 

***
  (Technical)
* How I parse/read the data from the SD card

***
## Requirements for SD card

### SD card requirments

Card should be SDHC, but not a requirement.  
Needs to be formatted with FAT32 file system.  
The brain can only read and write up to 16GB, so you can make the partition smaller.  

## File/Folder structure 

`config.cfg`: 

## Folder structure

### logo wip

`/assets`: Store .png files, or .gif for any images for printing your logo to the brain.  

### backup wip

`/backup`: Stores latest source code in case you need it.  

### Config file syntax wip

`/config`: Stores config.ini file for the settings of the robot.  

`config/config.cfg`:

;Config File  
[robotConfig]  
MAXOPTIONSSIZE=4  
[logo]  
PRINTLOGO=true  
LOCALLOGO=false  
[controller]  
CTRLR1POLLINGRATE=25  
POLLINGRATE=5  
CTRLR2ENABLE=false  
[motorconfig]  
VISIONENABLE=false  
wip=test  
[users/team]  
teamnumber=11  
[beta]  
betacode=uF58FlLhU431q28cj599w47Ax5NRi  
[version]  
lastversionused=2.0pr3.3
lateststableversion=1.0  
latestprereleaseversion=2.0pr3.3
latestdevversion=2.0pr3.3

## Q&A

Q: Is a SD required?  
A: No, it is not. However, if you want beta fetures, you will need it for the beta code.  

## Known Bugs with SD card.
1: If the folders for the SD card do not exist, the program will fail to load it.  

`log.txt`: File for logs, in case the program needs debugging, these logs are helpful. 

# How the parser works

WIP!  