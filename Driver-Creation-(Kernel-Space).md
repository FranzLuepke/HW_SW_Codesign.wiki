# Driver Creation (Kernel Space)

## Files

### Makefile

`
KDIR ?= <linux-kernel-path>/socfpga-kernel-dev/KERNEL

default:
	$(MAKE) -C $(KDIR) ARCH=arm M=$(CURDIR)

clean:
	$(MAKE) -C $(KDIR) ARCH=arm M=$(CURDIR) clean

help:
	$(MAKE) -C $(KDIR) ARCH=arm M=$(CURDIR) help
`

### Kbuild

`obj-m := custom_leds.o`

### Driver file (C code)

Your driver.

`
// Linux imports
// Prototypes
// Structs
// Module device table
// Functions
// module_init and module_exit calls
// Information about kernel module
`

## Cross compile

### Binary Toolchain
`export CROSS_COMPILE=<Linaro-binary-toolchain-path>/gcc-linaro-6.5.0-2018.12-x86_64_arm-linux-gnueabihf/bin/arm-linux-gnueabihf-`

`make`

`make clean`

`make install`