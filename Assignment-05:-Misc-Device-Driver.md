In this assignement we transforms a Linux kernel module into a misc character device driver /dev/fortytwo. It handles read/write operations, interacts with the student login, and uses dynamic minor numbers. The exercise deepens understanding of Linux kernel driver development.

## Documentation

-    [Misc Device Driver - Tutorial](https://embetronicx.com/tutorials/linux/device-drivers/misc-device-driver/)
-    [Misc Device Driver - Video Tutorial](https://www.youtube.com/watch?v=kX7Mqw_e3JA)
-    [Errors Codes] (https://docs.kernel.org/userspace-api/media/gen-errors.html) 

## Step-by-Step Guide

-    First copy your [Assignment 01](https://github.com/jbettini/Little-Penguin-1/tree/main/Assignment01) files into your repository.
-    Add the following structures to your [main.c](https://github.com/jbettini/Little-Penguin-1/blob/main/Assignment01/main.c) file:

```
static const struct file_operations fops = {
	.owner = THIS_MODULE,
	.write = my_write,
	.read = my_read,
	.open = my_open,
	.release = my_close,
};

static struct miscdevice my_misc = {
	.name = "fortytwo",
	.minor = MISC_DYNAMIC_MINOR,
	.fops = &fops,
};
```

-    


-    Register the misc Device, and Unregister the Misc Device in init and exit function of the module : 
```

```