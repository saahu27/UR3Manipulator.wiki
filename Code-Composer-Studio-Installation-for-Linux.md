# Installation Instructions
CCS requires a 64-bit distribution of Linux. 32-bit distributions are not supported with current versions of CCS.

## Pre-Installation Steps:
Update system:
```console
sudo apt-get update
```
Install dependent libraries:
```console
sudo apt-get install libc6-i386 libusb-0.1-4 libgconf-2-4 libncurses5 libpython2.7 libtinfo5
```
## Installing Code Composer Studio:
Download the Code Composer Studio setup files using this [link](https://dr-download.ti.com/software-development/ide-configuration-compiler-or-debugger/MD-J1VdearkvK/12.0.0/CCS12.0.0.00009_web_linux-x64.tar.gz).

Open a terminal window using `Ctrl` + `Alt` + `t` and run the following command to navigate to the directory where the setup is downloaded:
```console
cd ~/Downloads
```
Extract the setup archive:
```console
tar -xvzf CCS12.0.0.00009_web_linux-x64.tar.gz 
```
Run the installation wizard:
```console
./ccs_setup_12.0.0.00009.run
```