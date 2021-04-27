#  Linux Kernel

The Linux kernel is a free and open-source, monolithic, modular, multitasking and Unix-like operating system kernel.

##  Kernel space and User space

A module runs in the kernel space and applications run in the user space.

## Kernel modules

* Go to your module's folder in root:

`cd /root/<your-module-path>`

* Insert your module:

`insmod <module>.ko`

* Check if your module was inserted:

`lsmod`

* Write (in this example a 0) to your running module:

`echo -n -e '\x0' > /dev/<dev-module-name>`

* Check your modules printk log:

`tail -30 /var/log/kern.log`
