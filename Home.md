esd CAN PCI 200 series and PCI 331 series linux driver setup
===


ubuntu specific
---
1. Install Ubuntu 14.04 `lsb_release -a` (`uname -r` kernel 3.19.0-25-generic, `uname -m` i686 32 bit).
2. `sudo apt-get update & sudo apt-get install openssh-server`

drv compile
---
1. Copy following 2 files to ~ directory via WinSCP, and `tar -zxv -f esdcan-pci331-linux-2.6.x-x86-3.10.1.tgz.tar` it to ~.
esdcan-pci331-linux-2.6.x-x86-3.10.1.tgz.tar
esdcan-pci200-linux-2.6.x-x86-3.10.1.tgz.tar

2. To build kernel driver, `cd esdcan-pci331-linux-2.6.x-x86-3.10.1 && sudo make` or `sudo make all`, ignore any warning message. There will be *esdcan-pci331.ko* or *esdcan-pci200.ko* file created in directory src.

3. If kernel updated, the driver need to be built once again. `sudo make clean ; sudo make all`.

200 specific
---
because PCI200 series cards can be supported by linux socketcan after kernel 2.6.25, you need to disable the socketcan driver before you try to install esd ntcan driver. you can find the code snippet from the script below.

drv and env setup
---
1. `~/pci200_pci331_setup.sh 331` or `~/pci200_pci331_setup.sh 200`
2. `cantest`, check if following node can be seen by cantest
`Available CAN-Devices:`
`Net   1: ID=CAN_PCI331 (1 ports) Serial no.: N/A Versions (hex): Lib=4.0.00 Drv=3.A.01`
`HW=1.1.04 FW=0.C.24 (0.0.00)...`

more info
---
[pci200_pci331_setup_32bit.sh](pci200_pci331_setup_32bit.sh)
[pci200_pci331_setup_64bit.sh](pci200_pci331_setup_64bit.sh)
