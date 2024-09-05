

***

**What we did in this lab**

1. Changing the ad01 VM's network adapter to the proper LAN

In Vsphere I edited ad01 virtual hardware settings so that it was on the correct LAN

EX:
* Right click on ad01, edit settings
* Select the "Network Adapter 1" drop down and change it to "SYS-255-02-LAN"

<img width="884" alt="image" src="https://github.com/user-attachments/assets/c7672724-fd2a-4710-8efa-d38f28877cc6">


***

2. Host and network configuration

Using server manager and Windows "Network and Internet settings," I set the proper IP address, Netmask, Gateway, and DNS as well as changed my computer name to, "ad01-connor"

EX:
Network Configuration

* Click on the internet tab in the bottom right of the home screen, Network and Internet settings 

<img width="357" alt="image" src="https://github.com/user-attachments/assets/96bfdab3-f288-45e8-ab6f-a68c1c6a9a6a">

* Change adapter options
* Double click Ethernet
* Properties
* Click on IPv4, properties 
* Fill out the proper configurations:
   * IP Address:  10.0.5.5
   * Netmask: 255.255.255.0
   * Gateway 10.0.5.2 
   * DNS 10.0.5.2

<img width="406" alt="image" src="https://github.com/user-attachments/assets/9fa78ffa-1863-4397-b32c-9e4a2d9c4510">


Host configuration 
* Open Server Manager
* Select the local server tab on the left
* Select Computer name, change
* Change the computer name to "ad01-connor"


***

3. Installing the ADDS role 

Using Server Manager I added the ADDS role and started the installation

EX:
* In server manager click "manage" in the top right, add Roles and Features 
* Click next until you get to the "server roles" tab
* Click on "Active Directory Domain Services", add features
<img width="399" alt="image" src="https://github.com/user-attachments/assets/00a0ce25-085e-41d2-ab22-ce7fee8f4346">

* Click next until you can start the install








***

**Definitions**

Active Directory Domain Services- 







Other: 
Administrator Password: Lacrossekid3

