# Assignment 01: Hello World Module

In this assignment, you will create a simple "Hello World" kernel module. This module will print messages to the kernel log when loaded and unloaded.

## Documentation :

For further reading and detailed explanations, refer to the following resources:

-   [Build external kernel modules](https://docs.kernel.org/kbuild/modules.html)
-   [Kernel printing function](https://www.kernel.org/doc/html/next/core-api/printk-basics.html)

Useful Commands :
-   [insmod](https://man7.org/linux/man-pages/man8/insmod.8.html)
-   [rmmod](https://man7.org/linux/man-pages/man8/rmmod.8.html)
-   [lsmod](https://man7.org/linux/man-pages/man8/lsmod.8.html)
-   [dmesg](https://man7.org/linux/man-pages/man1/dmesg.1.html)

##  Step-by-Step Guide
1. Write the C Code for the Module :
-   The kernel module requires two primary functions: one for initialization and one for cleanup. You have two options for defining these functions:
    -   Option 1: Basic Method
    Use the default function names init_module and cleanup_module. This method is simple but less flexible:
    ```
        int init_module(void)
        void cleanup_module(void)
    ```
    -   Option 2: Using Macros
        For more control and better practice, define custom function names using the __init and __exit macros. This method provides flexibility and clarity:
    ```
        static int __init my_init(void)
        static void __exit my_exit(void)
        module_init(my_init);
        module_exit(my_exit);
    ```
-   **__init**: Marks the initialization function, which is only used during module loading.
-   **__exit**: Marks the cleanup function, which is only used during module unloading.

-   And now just Use printk inside your function to send messages to the kernel log. The typical usage is:
```
    printk(KERN_INFO "Message: %s\n", arg);
```
-   This function allows you to log messages at various levels of severity (e.g., KERN_INFO, KERN_WARNING).

-   For a practical example, refer to the [main.c](https://github.com/jbettini/Little-Penguin-1/blob/main/Assignment01/main.c) file in the repository. This file contains a complete implementation of the Hello World module.

2. Write the Makefile : 

-   To compile your kernel module, you need to create a Makefile. This file tells the make utility how to build your module and manage the compilation process. Below is a step-by-step guide and an example Makefile.
-   Structure of the Makefile
    -   Specify the Kernel Directory: This is where the kernel build system is located. It is usually specified as /lib/modules/$(shell uname -r)/build.
    -   Define Module Name: This is the name of your kernel module and the corresponding object file.
    -   Define the Kernel Build Rules: Use the kernel build system’s rules to compile your module.
-   Refer to [Makefile](https://github.com/jbettini/Little-Penguin-1/blob/main/Assignment01/makefile) for an example of a Makefile used in this project.
-   For a deeper understanding of creating Makefiles for external kernel modules, see [Build external kernel modules](https://docs.kernel.org/kbuild/modules.html).


3. Use The Module :

-   Now just load the module and check if is working, first load the module :
```
    make && insmod main.ko
```
-   Verify if the module is loaded successfully :
```
    root@localhost ~/L/Assignment01 (main)# lsmod
    Module                  Size  Used by
    main                   12288  0
```
-   Check the kernel log :
```
    root@localhost ~/L/Assignment01 (main) [127]# dmesg | tail -1
    [ 7870.320884] Hello, World!
```
-   Remove the module :
```
    rmmod main.ko
```
-   Check the kernel log :
```
    root@localhost ~/L/Assignment01 (main)# dmesg | tail -1
    [ 7977.287816] Cleaning up module.
```
-   Ensure you have root privileges (sudo) for the insmod, rmmod, and make commands.
-   Adjust module names and file paths according to your specific setup.
