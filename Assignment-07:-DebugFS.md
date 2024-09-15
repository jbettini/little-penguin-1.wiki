In this assignment, you will create a kernel module that sets up a DebugFS directory with three virtual files—id, jiffies, and foo—each with specific read/write behaviors, permissions, and proper memory cleanup on module removal.

## Documentation 
-    [DebugFS Kernel Doc](https://docs.kernel.org/filesystems/debugfs.html)
-    [Multi Source Module](https://docs.kernel.org/kbuild/modules.html)
-    [DebugFS Functions](https://elixir.bootlin.com/linux/v6.10.5/source/fs/debugfs)
-    [DebugFs Exemple](https://github.com/linyaa-kiwi/debugfs-tutorial/tree/main)
-    [Jiffies Functions](https://elixir.bootlin.com/linux/v6.10.5/source/kernel/time/jiffies.c)
-    [Utils Functions](https://elixir.bootlin.com/linux/v5.17/source/fs/libfs.c#L756)
-    [Mutex Functions](https://elixir.bootlin.com/linux/v6.10.5/source/tools/perf/util/mutex.c)
-    [Mutex Tutorial](https://embetronicx.com/tutorials/linux/device-drivers/linux-device-driver-tutorial-mutex-in-linux-kernel/#mutex_lock_interruptible)