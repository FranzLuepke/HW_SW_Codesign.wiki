#  Linux Kernel

##  Kernel space and User space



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
