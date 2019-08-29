While the Omega2 comes with a decent 64MB of RAM, and the Omega2+ with 128MB, you might find yourself in a situation where this is simply not enough! This tutorial will walk you through how you can use USB Storage and a Swap File to extend the amount of memory available to your Omega.

**What is a Swap File?**

A Swap File is a special file on a disk drive or flash storage that is used by the operating system to store information not currently being used by the device’s RAM. This allows the system and programs to use more memory than just by using the physically available RAM memory. 
Swap Files, therefore, implement virtual memory. This is also known as paging and is used in every modern desktop and mobile operating system to manage and optimize the use of memory. 
For more information, check out the Wikipedia article on Paging.



First, we will install the swap-utils and block-mount packages that will allow us to create and use Swap Files:


`opkg update `

`opkg install swap-utils block-mount`

**SD Storage**

For the purposes of this tutorial, let’s assume the USB device was mounted to /mnt/mmcblk0p1.

**Create Swap File on the SD storage**

Now we need to create the file on the USB drive that will be used as the Swap file using the dd utility. This utility is meant to convert, copy, and write files. It is very powerful and writing to an unintended location can severely damage your system. It can potentially be very destructive if used incorrectly. Be extremely careful when using dd! We will run the following dd command:


`dd if=/dev/zero of=/mnt/mmcblk0p1/swap.page bs=1M count=1023`

**Setup the Swap File**

Now that the Swap File has been created, we need to tell Linux to setup this file as a swap area:
`mkswap /mnt/mmcblk0p1/swap.page`
Running the `free`  command will show that nothing has changed yet:

`root@Omega-1302:~# free `

`total used free shared buffers `

`Mem: 61152 42528 18624 96 11648 `

`-/+ buffers: 30880 30272 Swap: 0 0 0`

**Activate the Swap File**

We’re finally ready to activate the Swap File and actually expand our available memory:
`swapon /mnt/mmcblk0p1/swap.page`

Now, when we run free again, we will see that the Swap row is populated:

`root@Omega-1302:~# free `

`total used free shared buffers `

`Mem: 61152 42644 18508 96 11648 `

`-/+ buffers: 30996 30156 `

`Swap: 262140 0 262140`

**Going Further**

It’s a little problematic that the Swap File needs to be activated manually after every boot, so let’s automate this!

**Automatically Mount the USB using Block + Fstab**


In order to automatically activate the Swap File, we will need to set up automounting for your USB using a different method than the default tool on the Omega2. The file /etc/fstab contains information on how to automate mounting partitions (like our USB drive).

Make sure your USB drive is plugged into the Omega. We will tell the Omega to detect the information for the drive and save it in our fstab configuration with the following command:
`block detect > /etc/config/fstab`

Now the Omega has an `fstab`  entry in `uci`  for this specific USB drive. Let’s update the `uci`  entry so that it will mounted automatically.

First, let’s see the current configuration by running `uci` `show` `fstab`  . It will output something like the following:

`fstab.@global[0]=global `

`fstab.@global[0].anon_swap='0' `

`fstab.@global[0].anon_mount='0' `

`fstab.@global[0].auto_swap='1' `

`fstab.@global[0].auto_mount='1' `

`fstab.@global[0].delay_root='5' `

`fstab.@global[0].check_fs='0' `

`fstab.@mount[0]=mount `

`fstab.@mount[0].target='/mnt/sda1' // we'll use this path for automounting `

`fstab.@mount[0].uuid='' // eg. '19BF-3A86' `

`fstab.@mount[0].enabled='0'`
Now let’s enable the mount[0]  device:
`uci set fstab.@mount[0].enabled='1' `

`uci commit fstab`
**Making Sure `fstab`  is Enabled**
ust to be safe, let’s enable fstab to run at boot:
`/etc/init.d/fstab enable `

`block mount`
**Restarting fstab**
If you need to change your fstab configuration, the following command can be used to restart the process so the changes will take effect:
`block umount;block mount`