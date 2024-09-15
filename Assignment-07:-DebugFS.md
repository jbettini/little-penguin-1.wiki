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