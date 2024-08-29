In this lab I set up a small enterprise network environment by configuring Pfsense (a virtual fire wall) and a windows 10 workstation using VMware and vSphere. I created network connection by assigning network interfaces and IP addresses, that allows for communication between the VMs and the internet.

***

**What we did in the Lab:** 

1. Double checking and adding a New network adapter to Pfsense VM

In vSphere I doubled checked that "Network adapter 1" was assigned to the proper WAN and added a new network adapter, "Network adapter 2" to connect to the proper LAN

EX: 
* click on fw01, right click, edit settings
* network adapter 1 was assigned to the proper WAN, "SYS255-02-WAN"
* Add new device, network adapter, use the drop-down menu to select the proper LAN, "SYS255-02-LAN-connor.mccracken"

![image](https://github.com/user-attachments/assets/8b06d7e1-85ef-4d67-a755-259fe41b4ea6)



2. Assigning Interfaces in Pfsense VM

I set the IP addresses for the WAN upstream gateway and the LAN's IP address using the Pfsense console

EX:
WAN
* In the console type "2" to set Interface IP, type "1" to select WAN 
* don't use DHCP 
* 24-bit subnet mask "255.255.255.0"
* Upstream gateway is my personal IP address, **"10.0.17.108"**



***


**Important information about the lab:**


***


**Definitions:**
WAN
LAN
Pfsense
Upstream Gateway



