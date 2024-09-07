

***

**What we did in this lab**

1. Changing the ad01 VM's network adapter to the proper LAN

In Vsphere I edited ad01 virtual hardware settings so that it was on the correct LAN

EX:
* Right click on ad01, edit settings
* Select the "Network Adapter 1" drop down and change it to "SYS-255-02-LAN"

<img width="884" alt="image" src="https://github.com/user-attachments/assets/c7672724-fd2a-4710-8efa-d38f28877cc6">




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




3. Installing the ADDS role 

Using Server Manager I added the ADDS role and started the installation

EX:
* In server manager click "manage" in the top right, add Roles and Features 
* Click next until you get to the "server roles" tab
* Click on "Active Directory Domain Services", add features
<img width="399" alt="image" src="https://github.com/user-attachments/assets/00a0ce25-085e-41d2-ab22-ce7fee8f4346">

* Click next until you can start the install



4. Configuring the server to be the primary domain controller for my domain (connor.local)

Using Server manager I promoted the server to a domain controller 

EX:
* In server manger click on the flag with a yellow "!" 
* Click "Promote this server to a domain controller"
* In the "deployment configuration" tab click "add a new forest", type "connor.local"
* Type in a DSRM password, "Lacrossekid3"
* Click next until you can start the install



5. Adding a DNS record for fw01

Using DNS Manager in Server Manager and forward and reverse lookup zones, I created a DNS record so that I can resolve "fw01.connor.local" to the I.P. "10.0.5.2." This is important because we can only access fw01 by IP address, not by name. 

EX:

**Forward Lookup Zone**

* Open server manager, click the DNS tab
* Right click on "AD01-CONNOR", select "DNS Manager"
* Click the drop down for "Forward Lookup Zones"
* Right click "connor.local", "New Host A or AAAA"
* In the "name" field type "fw01-connor", in the "IP address" field type, "10.0.5.2"
* Check the, "Update associated pointer (PTR) record" 
<img width="600" alt="image" src="https://github.com/user-attachments/assets/03923e80-476b-4df2-85a2-13a3ba36b99d">

**Reverse Lookup Zone**

* Right click "Reverse Lookup Zones"
* Click next until you get to Network ID, type "10.0.5"
* Click next until finished 

**Create a new PTR record from the A record of "fw01-connor" and "ad01-connor"**

* Click back on "connor.local" from the "Forward Lookup Zone" tab 
* Right click on "ad01-connor", properties
* Uncheck "Update associated pointer (PTR) record", click apply, ok
* Right click again on "ad01-connor" , properties
* Check "Update associated pointer (PTR) record", click apply, ok
* Repeat those same 4 previous steps for "fw01-connor" 
* Click the drop down menu for "Reverse Lookup Zones", select 5.0.10.in-addr.arpa
* The reverse dns entry for fw01 (10.0.5.2.) and ad01 (10.0.5.5) should now be in the 5.0.10 reverse lookup zone
![image](https://github.com/user-attachments/assets/e17a9890-75bc-4d95-af45-f0f665fe155d)



***

Important information in this lab

***

**Definitions**

Active Directory Domain Services- 

Forward lookup zone (DNS)- 
Reverse lookup zone (DNS)- 


***

Other: 
Administrator Password: Lacrossekid3

