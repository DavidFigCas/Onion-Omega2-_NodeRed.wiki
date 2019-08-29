Now that we’ve told the Omega to automount the USB drive, we need to tell it to activate the Swap File when it starts up. There’s a file called `/etc/rc.local ` where you can put terminal commands that will be run automatically after every boot. This is perfect for what we’re trying to do.

We need to add a snippet of code to tell the Omega to look for the swap.page  file we created earlier and activate it. From our example, the USB drive would be mounted at` /mnt/sda1` . Add the following to your `/etc/rc.local`  file, where SWAP_FILE  is the full path where swap.page  will be:



`### activate the swap file on an external USB drive`
`SWAP_FILE="/mnt/sda1/swap.page" `
`if [ -e "$SWAP_FILE" ]; then `
`swapon $SWAP_FILE `
`fi`


Make sure this code is placed above the` exit 0`  line that already exists in the file!

After adding this code, reboot your Omega with the USB drive still plugged in. Run free to confirm the Swap File is indeed being used:

`root@Omega-1302:~# free `
`total used free shared buffers `
`Mem: 61152 42644 18508 96 11648 `
`-/+ buffers: 30996 30156 `
`Swap: 262140 0 262140 `