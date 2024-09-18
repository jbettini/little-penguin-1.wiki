In this assignment, you will create a kernel module that sets up a DebugFS directory with three virtual files—id, jiffies, and foo—each with specific read/write behaviors, permissions, and proper memory cleanup on module removal.

## Documentation 

-    [DebugFS Kernel Doc](https://docs.kernel.org/filesystems/debugfs.html): This document provides an overview of DebugFS, a special filesystem in the Linux kernel used for debugging and development purposes.
-    [Multi Source Module](https://docs.kernel.org/kbuild/modules.html): This page explains how to build kernel modules from multiple source files, facilitating modular development in the Linux kernel.
-    [DebugFS Functions](https://elixir.bootlin.com/linux/v6.10.5/source/fs/debugfs): This source code reference lists the functions implemented in DebugFS, detailing their usage and functionality within the kernel.
-    [DebugFs Example](https://github.com/linyaa-kiwi/debugfs-tutorial/tree/main): This GitHub repository contains practical examples and tutorials on how to use DebugFS in Linux kernel modules.
-    [Jiffies Functions](https://elixir.bootlin.com/linux/v6.10.5/source/kernel/time/jiffies.c): This source file provides the implementation of functions related to jiffies, which are used for timekeeping in the Linux kernel.
-    [Utils Functions](https://elixir.bootlin.com/linux/v5.17/source/fs/libfs.c#L756): This section of the source code includes utility functions for filesystem operations in the Linux kernel.
-    [Mutex Functions](https://elixir.bootlin.com/linux/v6.10.5/source/tools/perf/util/mutex.c): This source file contains the implementation of mutex functions used for thread synchronization in the Linux kernel.
-    [Mutex Tutorial](https://embetronicx.com/tutorials/linux/device-drivers/linux-device-driver-tutorial-mutex-in-linux-kernel/#mutex_lock_interruptible): This tutorial explains how to use mutexes in Linux kernel device drivers, emphasizing the differences between locking mechanisms.

## Step by Step Guide

In this guide, I explain the step-by-step implementation of all the necessary files, covering their functionality, read/write operations, permissions, and memory management to complete the assignment requirements.

### Makefile

-    Take the Makefile from Assignment 01 and modify the obj line to include all source files required for this assignment :
```
obj-m := debugfs.o
debugfs-objs := foo.o jiffies.o id.o main.o
```
--------------------------------------------------------------------------------------------
### Header

-    Create a header file, and add all necessary function declarations from your source files, along with a structure to handle each virtual file and the parent directory :
```
struct module_data {
	struct dentry *dir;
	struct dentry *id_file;
	struct dentry *jiffies_file;
	struct dentry *foo_file;
};
```
-    For each virtual file, ensure you declare the corresponding file operations: : 
```
extern const struct file_operations id_fops;
extern const struct file_operations jiffies_fops;
extern const struct file_operations foo_fops;
extern struct mutex foo_mutex;
```
--------------------------------------------------------------------------------------------
### Main
#### Init fun
-    First, in main, within the init function, create the fortytwo folder as a debugfs entry, kmallox our data_struct and initialize the mutex:
```
mutex_init(&foo_mutex);
data = kmalloc(sizeof(struct module_data), GFP_KERNEL);
if (!data) {
	pr_err("Failed to allocate memory for module_data\n");
	return -ENOMEM;
}
data->dir = debugfs_create_dir("fortytwo", NULL);
if (!(data->dir)) {
	pr_err("Error: debugfs_create_dir failed, check if the kernel has been built with debugfs support");
	return -ENODEV;
}
```
 
-    Later, add the creation of each file requested in the subject, once the code for each file is completed.

#### Exit Fun

-    Here its easy remove recursivly the debugfs directory and free our data_struct :
```
if (data) {
	debugfs_remove_recursive(data->dir);
	kfree(data);
}
```

#### Fail Fun

-    This fun is here to Handles error by cleaning up debugfs directory, logging an error message, and returning -ENOMEM:
```
static int fail(char *Error)
{
	debugfs_remove_recursive(data->dir);
	pr_err("%s", Error);
	return -ENOMEM;
}
```

--------------------------------------------------------------------------------------------

### Id File

-    This part is simple—start by copying the contents of your [misc.c](https://github.com/jbettini/Little-Penguin-1/blob/main/Assignment05/misc.c) file from Assignment 05 into your id.c file:
```
cat ../Assignment05/misc.c > id.c
```

-   Remove the _init and _exit functions from the file, as they're not needed.

-   Make sure to export the fops structure properly:
```
const struct file_operations id_fops = {
	.owner = THIS_MODULE,
	.write = id_write,
	.read = id_read,
	.open = id_open,
	.release = id_close,
};
EXPORT_SYMBOL(id_fops);
```
-    Now, we can create the file in the main :
```
data->id_file = debugfs_create_file("id", 0666, data->dir, NULL, &id_fops);
if (!(data->id_file))
	return fail("Error: debugfs_create_file failed.");
```

--------------------------------------------------------------------------------------------

### Jiffies File

-    Include the necessary headers : 
```
#include <linux/jiffies.h>
#include <linux/types.h>
```

-    In the open function, prevent write access: : 
```
if (file->f_mode & FMODE_WRITE) {
	pr_err("Error: Jiffies Device - Open function called with write permissions\n");
	return -EPERM;
}
```

-    Implement the read function:
     -    Get the current jiffies value using get_jiffies_64().
     -    Format this value into a buffer using snprintf().
     -    Use simple_read_from_buffer() to send the content to the user.
Example : 
```
char buf[64];
u64 jiffies = get_jiffies_64();
int len = snprintf(buf, sizeof(buf), "%llu", jiffies);

return simple_read_from_buffer(user_buf, user_len, ppos, buf, len);
```

-    Create the operation file, and export the symbol:

```
const struct file_operations jiffies_fops = {
	.owner = THIS_MODULE,
	.read = jiffies_read,
	.open = jiffies_open,
	.release = jiffies_close,
};
EXPORT_SYMBOL(jiffies_fops);
```

-    Update the main to create the jiffies file in the debugs folder:

```
data->jiffies_file = debugfs_create_file("jiffies", 0444, data->dir, NULL, &jiffies_fops);
if (!(data->jiffies_file))
	return fail("Error: debugfs_create_file failed.");
```

--------------------------------------------------------------------------------------------

### Foo File

-    First, declare the same mutex as specified in the header file:

```
struct mutex foo_mutex;
```

-   Inside the open function lock the mutex to prevent race conditions. Use mutex_lock_interruptible to handle signals gracefully: 

```
if (mutex_lock_interruptible(&foo_mutex))
	return -EINTR;
```

**mutex_lock_interruptible**: Locks the mutex and can handle signals, making it preferable over a simple lock.

-    And unlock it in the close function:
```
mutex_unlock(&foo_mutex);
```

#### Read Function Implementation

-    In the read function, we utilize simple_read_from_buffer to perform the read operation. Ensure proper handling of the return value.

```
int ret = simple_read_from_buffer(user_buf, user_len, ppos, buf, len);

if (ret < 0)
	pr_err("Error: Foo Device Read function failed.");
else
	pr_info("Foo Device - Read function called\n");
return ret;

```

-   simple_read_from_buffer: Reads data from the buffer and manages user space copying.

#### Write Function Implementation

-    First, we check if the buffer is full by verifying if the total data to write (user_len + *ppos) exceeds the buffer's size (PAGE_SIZE). If true, the function returns -ENOMEM, signaling there's no more memory available:

```
if (user_len + *ppos > PAGE_SIZE)
	return -ENOMEM;
```
Example:

-   User tries to write 6000 bytes, but PAGE_SIZE = 4096. The first 4096 bytes are written.
-   On the second write attempt, the function exits as ppos has advanced, and no more space is available.

-    Next, the function writes the data from the user buffer (user_buf) to the kernel buffer (buf) using simple_write_to_buffer. The current position (ppos) is updated, and the total length written is stored in len. And the number of bytes written is returned:
```
int ret = simple_write_to_buffer(buf, PAGE_SIZE, ppos, user_buf, user_len);

len = *ppos;
return ret;
```

-    Now just add the create the file operation, export the symbol and edit the main to create the file inside the debugfs directory:
```
const struct file_operations foo_fops = {
	.owner = THIS_MODULE,
	.read = foo_read,
	.write = foo_write,
	.open = foo_open,
	.release = foo_close,
};
EXPORT_SYMBOL(foo_fops);
```

-    Main edit:
```
	data->foo_file = debugfs_create_file("foo", 0644, data->dir, NULL, &foo_fops);
	if (!(data->foo_file))
		return fail("Error: debugfs_create_file failed.");
	pr_info("Module Debugfs Created.\n");
```

###    Appendix

-    You can use this [script](https://github.com/jbettini/Little-Penguin-1/blob/main/Assignment07/test.sh) to test your module, dont forget to modify your login inside the script.