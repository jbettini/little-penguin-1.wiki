In this assignement we transforms a Linux kernel module into a misc character device driver /dev/fortytwo. It handles read/write operations, interacts with the student login, and uses dynamic minor numbers. The exercise deepens understanding of Linux kernel driver development.

## Documentation

-    [Misc Device Driver - Tutorial](https://embetronicx.com/tutorials/linux/device-drivers/misc-device-driver/)
-    [Misc Device Driver - Video Tutorial](https://www.youtube.com/watch?v=kX7Mqw_e3JA)
-    [Error Codes](https://docs.kernel.org/userspace-api/media/gen-errors.html) 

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

### Open and Close Functions

These two functions are basic. They will simply display a message indicating that our virtual file has been opened or closed. There's nothing special to handle in these functions.

### Write Function

The objective of this function is to verify that the data written to the char device exactly matches the user's login.

#### Steps:

-   Size verification: The subject requires that only the string corresponding to the login should be written. The login has a fixed size, so we check the size of the written data before processing it, which allows us to avoid copying unnecessary data:

```
    if (user_len != LOGIN_SIZE) {
        printk(KERN_INFO "Misc Device - Write function called with incorrect login size\n");
        return -EINVAL;
    }
```

-   Copy from user space: Once the size is validated, we copy the data sent by the user into a kernel-side buffer. This allows us to manipulate this data safely:

```
    if (copy_from_user(buf, user_buf, LOGIN_SIZE)) {
        printk(KERN_INFO "Misc Device - Error copying data from userspace\n");
        return -EFAULT;
    }
```

-   Login validation: Then, we compare the copied data with the expected login. If they don't match, we return an error:

```
    if (memcmp(buf, LOGIN, LOGIN_SIZE) != 0) {
        printk(KERN_INFO "Misc Device - Write function called with incorrect login\n");
        return -EINVAL;
    }
```

-   If everything is correct, we return the size of the login to indicate that the operation was successful.

### Read Function

This function should allow reading the login from the char device. We'll handle the offset to allow progressive reading of the data:

#### Steps:

-    User buffer verification: We start by checking if the buffer provided by the user is valid (non-null) and if the offset hasn't already reached the end of the file (EOF). If the offset exceeds or reaches the login size, there's nothing left to read.

```
    if (!user_buf)
        return -EINVAL;
    if (*offset >= LOGIN_SIZE)
        return 0;
```
-   Calculate the number of remaining characters to read: We determine how many characters are left to read by subtracting the current offset from the total login size.

```
    int rest = LOGIN_SIZE - *offset;
```
-   Copy to user space: We calculate how many characters the user wants to read (user_len). If the request exceeds the number of remaining characters, we only read what's left. Then, we copy the login data to user space.

```
    int len = user_len >= rest ? rest : user_len;
    if (copy_to_user(user_buf, (LOGIN + *offset), len)) {
        printk(KERN_INFO "Misc Device - Error copying data to userspace\n");
        return -EFAULT;
    }
```

-   Update the offset: Finally, we update the offset based on the number of characters actually read.

```
    *offset += len;
```

These implementations should provide the basic functionality for your char device, allowing it to be opened, closed, written to (with login verification), and read from.

-   Don't forget to register and unregister your misc device, in your init and exit functions.

### Test

-   First Make and insmod your module : 

```
    root@localhost ~/l/Assignment05 (main)# make
    make -C /lib/modules/6.11.0-rc6-thor_kernel-jbettini-gf33b37a4f915/build M=/root/ll/Assignment05 modules
    make[1]: Entering directory '/sources/kernel/linux-6.11.0-rc6-thor_kernel'
    CC [M]  /root/ll/Assignment05/misc.o
    MODPOST /root/ll/Assignment05/Module.symvers
    CC [M]  /root/ll/Assignment05/misc.mod.o
    LD [M]  /root/ll/Assignment05/misc.ko
    make[1]: Leaving directory '/sources/kernel/linux-6.11.0-rc6-thor_kernel'
    root@localhost ~/l/Assignment05 (main)# insmod misc.ko
    root@localhost ~/l/Assignment05 (main)# lsmod
    Module                  Size  Used by
    misc                   12288  0
```

-   Now just execute this [script](https://github.com/jbettini/Little-Penguin-1/blob/main/Assignment05/test.sh), and check the output : 
```
root@localhost ~/L/Assignment05 (main)# bash test.sh
Checking multiple read

First read : jbettin
Second read : i

Checking cat

jbettini

Checking wrong write

test.sh: line 31: echo: write error: Invalid argument

Checking good write


Test finished
```
### Appendix

-   Don't forget to register and unregister your misc device, in the init and exit function.