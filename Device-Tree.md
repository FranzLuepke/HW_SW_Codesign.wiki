# Device Tree

The device tree is a data structure that describes the hardware components of a system in order for the operating system's kernel to get to know, use and manage them. Among this includes the CPUs, memories, buses and peripherals.

## Device Tree Generation

* Go to SoC EDS installation folder:

`cd ~/intelFPGA/19.1/embedded/`

* Run the embedded_command_shell bash file:

`./embedded_command_shell.sh`

* Go to your projects folders:

`cd <your-projects-folder>`

* Create dts file based on your sopcinfo file:

`sopc2dts --input soc_system.sopcinfo --output soc_system.dts --type dts --board soc_system_board_info.xml --board hps_common_board_info.xml --bridge-removal all --clocks`

* Create dtb file based on previously created dts file:

`dtc -I dts -O dtb -o soc_system.dtb soc_system.dts`

* Copy dtb file to your SD card:

`cp <your-projects-folder>/soc_system.dtb <your-SD-card-FAT32-partition>`