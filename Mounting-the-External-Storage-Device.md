Run the following commands and fill in mmcblk0p1 with your device’s name (eg. sda1).


`mkdir /mnt/mmcblk0p1 `

`mount /dev/mmcblk0p1 /mnt/`


**Duplicating the /overlay Directory**

Move the /overlay directory into the storage device that we just mounted by running the following command:

`mount /dev/mmcblk0p1 /mnt/ ; tar -C /overlay -cvf - . | tar -C /mnt/ -xf - ; umount /mnt/`


**Automatically Mount /overlay on Startup**
First install block-mount:

`opkg update `

`opkg install block-mount`

**Now generate the device’s fstab entry using block-mount:**


`block detect > /etc/config/fstab`


Then edit the `/etc/config/fstab` file to enable auto-mounting the /overlay directory:


`vi /etc/config/fstab`


Look for the line


`option target '/mnt/mmcblk0p1'`


and change it to:


`option target '/overlay'`


Then, look for the line:


`option enabled '0'`

and change it to

`option enabled '1'`

Save the file and restart the Omega:

`reboot`
