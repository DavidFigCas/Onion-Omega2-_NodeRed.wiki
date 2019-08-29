**Step One**

The Omega comes with enough flash storage to get started and working on projects, but if you need more it’s possible to extend the storage capacity using a USB drive or MicroSD card! This article will explain and outline the procedure for the pivot-overlay process. Basically we move the writeable portion of the Omega’s firmware to an external storage device such as a MicroSD card or USB drive. Then we expand the Omega’s filesystem to use the entire storage device.

We’ll cover how to:
Format a USB drive or MicroSD card using the Omega
Mount the external storage device in the Omega’s filesystem
Move the writeable portion of the filesystem to the storage device
Set it up to mount the filesystem from the storage device on boot
Format Your Storage Device to ext4
Installing the Tools
Since USB Kernel modules are pre-installed, on your Omega, install a filesystem tool by running the following commands:


`opkg update `

`opkg install e2fsprogs`


**These commands will:**
Revert the firmware to a clean slate
Ensure all storage opeartions are complete
Reboot the Omega for the changes to take effect
Formatting the Device
Now we need to find the name under which our device is listed in /dev. By default, devices with a single partition are listed as follows:

USB: sda1
MicroSD: mmcblk0p1
Devices with multiple partitions may have multiple entries such as sda2, mmcblk0p3, and so on. Choose the name of the partition that you want to use and continue below.

Run the following command and fill in your device’s name corresponding to one of the examples above:


`mkfs.ext4 /dev/mmcblk0p1`


It may warn you that the device contains a file system. Enter y to proceed. For a USB drive, the process should look something like this:


root@Omega-7ADD:/tmp/mounts# `mkfs.ext4 /dev/sda1 `

`mke2fs 1.43.3 (04-Sep-2016) `
`/dev/sda1 contains a vfat file system `

`Proceed anyway? (y,n) y `
`Creating filesystem with 3784448 4k blocks and 946560 inodes `

`Filesystem UUID: f5ca350a-d8e2-4334-8aa2-ee17d623c444 `
`Superblock backups stored on blocks: `
`32768, 98304, 163840, 229376, 294912, 819200, 884736, 1605632, 2654208 `

`Allocating group tables: done `
`Writing inode tables: done `
`Creating journal (16384 blocks): done `
`Writing superblocks and filesystem accounting information: done`