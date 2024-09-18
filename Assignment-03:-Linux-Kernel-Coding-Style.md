In this assignment, you will take a provided C file and modify it to adhere to the Linux kernel coding style guidelines. This exercise will help you understand the importance of code style consistency in large collaborative projects like the Linux kernel.

## Documentation
-   [Coding Style rules](https://www.kernel.org/doc/html/v4.10/process/coding-style.html)

## Provided Code
Below is the code that needs to be refactored:

```
#include <linux/module.h>
#include <linux/kernel.h>
#include <linux/delay.h>
#include <linux/slab.h>

int do_work(int *my_int, int retval) {
    int x;
    int y = *my_int;
    int z;

    for (x = 0; x < my_int; ++x)
    {
        udelay(10);
    }

    if (y < 10)
        /* That was a long sleep, tell userspace about it */
        pr_info("We slept a long time!");

    z = x * y;
    return z;
    return 1;
}

int my_init(void)
{
    int x = 10;
    x = do_work(&x, x);
    return x;
}

void my_exit(void)
{
}

module_init(my_init);
module_exit(my_exit);
```
## Step by Step Guide

-    Refactor the code to adhere to the [style guidelines](https://www.kernel.org/doc/html/v4.10/process/coding-style.html), including proper indentation, spacing, use of comments, naming conventions, and overall code structure. Additionally, simplify the code where possible by removing unnecessary lines, optimizing logic, and improving readability to make it more maintainable.
-    After making the necessary changes, ensure the code compiles and functions as expected. Testing your changes is crucial to confirm that no functionality has been broken during the refactoring process.
-   Use the coding style checker inside your kernel source repository to ensure your code respects the Linux norms: 
```
root@localhost ~/l/Assignment03 (main)# /sources/kernel/linux-v6.11-rc7-jbettini/scripts/checkpatch.pl --no-tree -f main.c
total: 0 errors, 0 warnings, 42 lines checked

main.c has no obvious style problems and is ready for submission.
```

#### Appendix

-   Refer to the [main.c file](https://github.com/jbettini/little-penguin-1/blob/main/Assignment03/main.c).
-   Use this [Makefile] to test your code, normally is take a long time to insmod your module.
-   The refactored code can be found [here](https://github.com/jbettini/Little-Penguin-1/blob/main/Assignment03/main.c).