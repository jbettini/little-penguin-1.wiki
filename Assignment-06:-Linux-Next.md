In this task, we'll compile and boot the "linux-next" kernel, which includes the latest development changes before integration into stable releases. This process is key for testing and contributing to kernel development.

## Documentation

-    [Linux Next Tree](https://git.kernel.org/pub/scm/linux/kernel/git/next/linux-next.git) Git tree

## Step by Step Guide

-    First Download the latest version of linux next, use a the last tag : 

```
git clone --branch <Git Tag> --depth 1 https://git.kernel.org/pub/scm/linux/kernel/git/next/linux-next.git
```

-    Clean the repository and copy the [config](https://github.com/jbettini/Little-Penguin-1/blob/main/Assignment00/config) file from Assignement 00 inside the repo : 

```
cd linux-next
make mrproper
cp /Path/to/Little-Penguin-1/Assignment00/config .config
```

-   Now, just follow the same steps detailed in [Assignment 00](https://github.com/jbettini/Little-Penguin-1/wiki/Assignment-00:-Custom-Kernel-Compilation) : 
```
make
make modules_install
export KVERSION="Your Kernel Version"
cp -iv arch/x86/boot/bzImage /boot/vmlinuz-$KVERSION
cp -iv System.map /boot/System.map-$KVERSION
cp -iv .config /boot/config-$KVERSION
grub-mkconfig -o /boot/grub/grub.cfg
```

### Appendix

-    Don't forget to reboot and to get the boot logs with : 
```
journalctl -b
```