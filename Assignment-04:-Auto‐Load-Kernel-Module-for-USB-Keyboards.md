In this assignment, you'll modify a kernel module to automatically load whenever a USB keyboard is connected.

## Documentation

[Usb Emulation] (https://qemu-project.gitlab.io/qemu/system/devices/usb.html)
[Udev Rules] (https://www.tecmint.com/udev-for-device-detection-management-in-linux)

## Prerequise
To launch your virtual machine in monitor mode, use the appropriate script for your operating system:
-    Linux Users: Use this [script](https://github.com/jbettini/Little-Penguin-1/blob/main/_Workdir/start_linux).
-    macOS Users: Use this [script](https://github.com/jbettini/Little-Penguin-1/blob/main/_Workdir/start_macos).

These scripts include the -device qemu-xhci option, which enables USB port virtualization within your system, allowing you to test USB-related functionalities effectively.

Ensure you have usbutils installed.
## Step by Step Guide

-    First add the folder assignement 04, the module hello word from Assignement 01.
-    Plug a keyboard using qemu monitor and check which variable is important to create a specific rule for usb keyboard : 
```
(qemu) device_add usb-kbd,bus=usb-bus.0,port=1,id=kbd00
```
Check the event inside your machine, to get the variable for the rule :
```
udevadm info --name=/dev/input/event3
P: /devices/pci0000:00/0000:00:03.0/usb1/1-1/1-1:1.0/0003:0627:0001.0001/input/input4/event3
M: event3
R: 3
U: input
D: c 13:67
N: input/event3
(...)
```