## Documentation

- [list_for_each_entry](https://archive.kernel.org/oldlinux/htmldocs/kernel-api/API-list-for-each-entry.html) - Linux kernel macro used to iterate over elements in a doubly linked list
- [current](https://jlmedina123.wordpress.com/2013/08/13/current-variable-and-task_struct/) - Linux kernel macro used to get a pointer to the task_struct of the currently running process
- [d_path](https://elixir.bootlin.com/linux/v6.10.5/source/fs/d_path.c#L265) - Linux kernel macro used to obtain the absolute path of a file descriptor as a string 
- [nsproxy](https://elixir.bootlin.com/linux/v6.10.5/source/include/linux/nsproxy.h#L32) - Linux kernel structure used to manage various namespaces 
- [mnt_namespace](https://elixir.bootlin.com/linux/v6.10.5/source/fs/mount.h#L8) - Linux kernel structure used to represent a mount namespace
- [mount](https://elixir.bootlin.com/linux/v6.10.5/source/fs/mount.h#L33) - Linux kernel structure used to describe a single filesystem mount point
- [path](https://elixir.bootlin.com/linux/v6.10.5/source/include/linux/path.h#L8) -  Linux kernel structure used to represent a file or directory path, including the associated dentry and vfs inode
- [vfsmount](https://elixir.bootlin.com/linux/v6.10.5/source/include/linux/mount.h#L69) - Linux kernel structure used to represent a filesystem mount point within the virtual filesystem (VFS) layer 
- [dentry](https://elixir.bootlin.com/linux/v6.10.5/source/include/linux/dcache.h#L82) - Linux kernel structure used to cache directory entries and facilitate efficient file path lookups 

## Step by Step Guide

### Init Fun

-    First Declare a proc entry in global:
```
static struct proc_dir_entry *proc_entry;
```
-    In your init function create your proc entry:
```
proc_entry = proc_create_single("mymounts", 0666, NULL, mounts_show);
```
proc_create_single is used to create a file in /proc with a simple read function, thus facilitating the exposure of kernel data to the user system

### Show Fun

-    In your show function, get the current mnt_namespace; this is where your rootfs mount point is stored::
```
struct mnt_namespace *ns = current->nsproxy->mnt_ns;
if (!ns) {
    seq_puts(m, "Error: Unable to access mount namespace\n");
    return 0;
}
```

### Traverse Mounts Fun

-    First you need to understand how my travers functions work: 
     -    I need three temporary variable, ```struct mount *child```, ```struct path path``` and ```char *buf```
     -    I use ```list_for_each_entry``` to parcour every curent child and recursively for the child of child
     -    ```struct path path```macro take the actual ```vfsmount```, and the ```struct dentry *mnt_root``` inside the ```vfsmount```
     -    Inside ```list_for_each_entry``` i get the current child path using ```d_path``` macro with ```&path, buf, PATH_MAX```in argument
     -    I print the child ```mnt_devname```and the path

-    The code : 
```
static void traverse_mounts(struct mount *mnt, struct seq_file *m)
{
struct mount *child;
struct path path;
char *buf = kmalloc(PATH_MAX, GFP_KERNEL);

list_for_each_entry(child, &mnt->mnt_mounts, mnt_child) {
        path.mnt = &child->mnt;
        path.dentry = path.mnt->mnt_root;
        seq_printf(m, "%-15s%s\n", child->mnt_devname, d_path(&path, buf, PATH_MAX));
        kfree(buf);
        traverse_mounts(child, m);
        }
}
```

### Appendix

-    Read every Documentation link to understand every thing, its important