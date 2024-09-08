In this assignment, you will create a patch to modify the EXTRAVERSION variable in the kernel Makefile. This patch will append -thor_kernel to the current version string. The patch will be formatted according to Linux kernel patch submission standards.

## Documentation
-   [Essential guide](https://www.kernel.org/doc/html/v4.17/process/submitting-patches.html#split-changes)
-   [Patch exemple](https://lore.kernel.org/all/172473069128.1652401.2724135187900239524.b4-ty@intel.com/T/#t)

## Step by Step Guide

-    First clone the repository :

```
    git clone --depth 1 https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git
```

-    Modify the Makefile: Open the Makefile in a text editor, locate the EXTRAVERSION line and append -thor_kernel :

```
    EXTRAVERSION = -<current_version>-thor_kernel
```

-    Now just create a signed commit:

```
    git add -A
    git commit -s
```

-    Explain what your commit does :

```
    Add patch to modify EXTRAVERSION in Makefile for kernel version string

    This commit updates the EXTRAVERSION field in the Makefile to append "-thor_kernel" to the kernel version string.
```

-    Create the patch :

```
    git format-patch -1 HEAD
```

-   Now you can follow the same instructions from [Assignment-00](https://github.com/jbettini/Little-Penguin-1/wiki/Assignment-00:-Custom-Kernel-Compilation) to configure and compile your new kernel. You can skip the make menuconfig step if you copy your .config file from [Assignment-00](https://github.com/jbettini/Little-Penguin-1/wiki/Assignment-00:-Custom-Kernel-Compilation) into the current assignment directory.

### Appendix

-   If you want to deploy the patch, copy your patch inside your linux repository and use :
```
    git am <Your patch name/path>
```
-   If you want to stop your patch deployement :
```
    git am --abort
```