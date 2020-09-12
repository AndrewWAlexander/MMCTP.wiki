## Overview
There are two methods to run MMCTP on windows. The most straightforward method is to use the windows executable. If you would like to get to know the code and make user defined modification, then you will have to run the source code through XoJo. XoJo is free to download and run through the debugger.  


### Executable manual install
1. Download the following
    1. MMCTP builds for [Windows](https://github.com/AndrewWAlexander/MMCTP/releases)
    1. Configuration folder [Configurations.zip](https://github.com/AndrewWAlexander/MMCTP/files/395214/Configurations.zip)
    1. plink.exe [available here](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)
    1. pscp.exe [available here](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)

2. Install instructions
    1. Move the MMCTP executable and configurations folder within C:\Program Files\McGill Medical Physics\MMCTP\
    1. Move plink.exe and pscp.exe to C:\

### Source code install
1. Download the following
    1. Clone the MMCTP repository:  ``git clone https://github.com/AndrewWAlexander/MMCTP.git`` 
    1. Obtain a version of XoJo: [XoJo](http://www.xojo.com/download/)
    1. Download the configuration folder: [Configurations](https://github.com/AndrewWAlexander/MMCTP/files/395214/Configurations.zip)
    1. plink.exe
    1. pscp.exe
2. Install instructions
    1. Move the configurations folder to within C:\Program Files\McGill Medical Physics\MMCTP\
    1. Move plink.exe and pscp.exe to C:\
2. Running the XoJo IDE
    1. Open the file mmctp.xojo_project within XoJo
