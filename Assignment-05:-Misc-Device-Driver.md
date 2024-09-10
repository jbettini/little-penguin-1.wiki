In this assignement we transforms a Linux kernel module into a misc character device driver /dev/fortytwo. It handles read/write operations, interacts with the student login, and uses dynamic minor numbers. The exercise deepens understanding of Linux kernel driver development.

## Documentation

-    [Misc Device Driver - Tutorial](https://embetronicx.com/tutorials/linux/device-drivers/misc-device-driver/)
-    [Misc Device Driver - Video Tutorial](https://www.youtube.com/watch?v=kX7Mqw_e3JA)

## Step-by-Step Guide

-    First copy your assignment 01 files into your repository.
-    Add the following structure to your main.c file:
```
struct miscdevice {
  int minor;
  const char *name;
  struct file_operations *fops;
};
```