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
