Assuming that you are connected to the Omega-XXXX WiFi, password: 12345678, and you enter to SSH or Web to the IP: 

192.168.3.1
root
password: onioneer


Now let’s connect the Omega to your WiFi network to give it Internet access. We’ll use the wifisetup command to help us.

Enter wifisetup in a terminal and you’ll see the following output:

root@Omega-2757:/# `wifisetup`

Onion Omega Wifi Setup

Select from the following:
1) Scan for Wifi networks
2) Type network info
q) Exit

Selection:
You can enter 1, and your Omega will scan for available networks:

Selection: 1
Scanning for wifi networks...

Select Wifi network:
1) BYB
2) studio sixteen
3) EG Energy
4) mayaaa
5) Authentic
6) OnionWiFi
7) Orpheus
8) Omega-18C2

Selection:
Enter your selection and you will be prompted for a password if required. Your network authentication type will be automatically detected in the scan:

Selection: 6
Network: OnionWiFi
Authentication type: WPA2PSK
Enter password:
Enter your password, and hit enter. Your Omega’s network adapter will restart and attempt to connect to the new network.

Since the network adapter is restarting, the Omega’s AP will go down and be inaccessible during this period, but it will come back up in roughly 30 seconds.

For more on the Omega’s wireless capabilities, see our guide to the Omega and Wireless.

To learn more about configuring the Omega’s WiFi connection, see our guide to using the command line to connect to WiFi.