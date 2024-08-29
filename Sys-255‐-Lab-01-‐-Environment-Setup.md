In this lab I set up a small enterprise network environment by configuring Pfsense (a virtual fire wall) and a windows 10 workstation using VMware and vSphere. I created network connection by assigning network interfaces and IP addresses, that allows for communication between the VMs and the internet.

***

**What we did in the Lab:** 

1. Double checking and adding a New network adapter to Pfsense VM

In vSphere I doubled checked that "Network adapter 1" was assigned to the proper WAN and added a new network adapter, "Network adapter 2" to connect to the proper LAN

EX: 
-click on fw01, right click, edit settings
-network adapter 1 was assigned to the proper WAN, "SYS255-02-WAN"
-Add new device, network adapter, use the drop-down menu to select the proper LAN, "SYS255-02-LAN-connor.mccracken"
![image](https://github.com/user-attachments/assets/3760f16b-a179-426d-844e-6bf9d08ca9b7)


2. Assigning Interfaces in Pfsense VM

I set the IP addresses for the WAN upstream gateway and the LAN's IP address

EX:




***


**Important information about the lab:**


***


**Definitions:**
WAN
LAN
Pfsense
Upstream Gateway



