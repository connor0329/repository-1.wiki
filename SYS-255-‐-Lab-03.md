***

# **What we did in this lab** 

### **1. Pre config Settings for "dhcp01"**

I configured "dhcp01" so that it was on the LAN before powering it on first and after powering on, logged in using the "default root password"

EX:

**Config for LAN**
* Right click on "dchp01-SYS-255-02", edit settings
* On the network adapter's drop down menu select, "SYS-255-02-LAN"

**Default root password**
* When prompted with "localhost login:", type "root"
* When prompted with "password:", type "Ch@mpl@1n!22"

### **2. Configuring dhcp01 network settings**

I configured dhcp01's, IP Address and Netmask, Gateway, DNS, Search Domain, Hostname using "nmtui"

EX:

* Type "nmtui"
* Click "Enter", on "Edit a connection", click "Enter" on "ens192"
* Use the arrow keys to get to "<Automatic>", click Enter on "<Automatic>", use the arrow keys to select "Manual", click Enter
* Use the arrow keys to get to "<show>" (right next to "<Automatic> in the IPv4 section), click Enter
* Click Enter on "<Add...>", type "10.0.5.3/24" 
* Using arrow keys go down to gateway, type "10.0.5.2"
* Go down to "DNS servers", click Enter on "<Add...>", type "10.0.5.5"
* Go down to "Search domains", click Enter on "<Add...", type "connor.local"
* It should look like this:
<img width="775" alt="image" src="https://github.com/user-attachments/assets/974bc5c3-f58f-4599-ae62-b4bcf644a2a9">


* Go all the way down to "OK" and click Enter
* Go all the way down to "Back", click Enter 
* Select "Set system hostname", click Enter, type "dhcp01-connor" 
* Go down to "<Quit>, click Enter, click Enter on "<OK>"

### **3. Adding a privileged user** 

I added a privileged user using commands and the wheel group, then logged in with that newly made privileged user

EX:

* Type "useradd connor", then type "passwd connor" 
* It will prompt you to type in a new password next to "New passowrd:", if done properly it will says "all authentication tokens updated successfully" (Password is "Lacrossekid3"
* Type "usermod -aG wheel connor" 
* Type "exit"
* Sign in with your new user
   * For "dchp01-connor login;" type "connor"
   * For "Password:" type "Lacrossekid3"
* You are now logged in as the privileged user

### 4. Adding A and PTR records for dhcp01 to the DNS configuration on ad01

I added A and PTR records for "dhcp01" to Server manager on "ad01" so I can resolve "dhcp01" IP address via hostname

EX:

* Open server manager, click the DNS tab
* Right click on "AD01-CONNOR", select "DNS Manager"
* Click the drop down for "Forward Lookup Zones"
* Right click "connor.local", "New Host A or AAAA"
* In the "name" field, type "dhcp01-connor", in the "IP address" field type, "10.0.5.3"
* Check the, "Update associated pointer (PTR) record"  
<img width="738" alt="image" src="https://github.com/user-attachments/assets/e3b62930-2911-4d9a-8adc-9bc642e1c28e">

### 5. Remote accessing "dhcp01" from "wsk01"

Using SSH in Windows Powershell I remotely accessed "dhcp01" from "wks01"

EX:

* Open Windows Powershell
* Type "ssh connor@dhcp01-connor"
* When prompted with "Are you sure you want to continue connecting (yes/no)?", type "yes"
![image](https://github.com/user-attachments/assets/3c172898-e84a-4661-93f9-27b82f03b782)

### 6. Making "sys255" a directory in my "home directory" on dhcp01 using ssh 

I made a "sys255" directory in my "home directory" using SSH on "wks01" and commands 

EX:

* Type "cd ~" 
* Type "mkdir sys255"



***




### **Important Information In this lab**

**What does adding a user to the wheel group do and why do I need to add a user to the wheel group?** [Wheel Group](#3-Adding-a-privileged-user)
* Adding a user to the "wheel" group gives that user administrative privileges, similar to the administrator group in Windows
* I needed to add a user to the "wheel" group to be able to perform administrative tasks without logging in as the root user

**Why did I have to add A and PTR records for "dhcp01" to the DNS configuration on "ad01"** [A and PTR](#4-Adding-A-and-PTR-records-for-dhcp01-to-the-DNS-configuration-on-ad01)
* Adding A and PTR records fir "dhcp01" to the DNS configuration on "ad01" allows devices in the network to resolve the hostname "dhcp01" to its IP address and perform reverse DNS lookups (IP address to hostname)

**What is SSH, How was it used, and How is it helpful** [SSH](#5-Remote-accessing-dhcp01-from-wsk01)
* SSH (Secure Shell) is a network protocol that allows secure, encrypted communication between two devices over a network
* Its commonly used to remotely access and manage servers or network devices securely
* SSH is used in the lab to remotely access "dhcp01" from "wks01" to perform administrative tasks, configure the system, and manage files
* SSH is helpful because it provides a secure way to manage systems remotely





***



 
### **What specific commands do**

**nmtui** - command line tool used to configure network settings in a user-friendly interface

**usermod -aG wheel** - used to add a user to the "wheel" group, which typically grants the user administrative privileges

**pwd** - Displays the full path of the current directory you are in within the terminal

**cd /home** - Changes the current directory to the "/home" directory

**ls** - Lists the files and directories in the current directory 

**cd ..** Changes the current directory to the parent directory of your current location

**ls -l** - Lists the files and directories in the current directory in "long format"

**man hier** - Opens the manual page that provides a detailed description of the standard directory structure of the linux filesystem, explaining the purpose and typical contents of each directory

**cd ~** - Changes the current directory to the user's home directory

**mkdir** - Used to create a new directory (you need to specify the name what directory you want to create)

**groups** - Displays the groups that the current user belongs to 

**sudo** - Allows a permitted user to execute a command with elevated (root or admin) privileges 

**sudo -i** - Opens an interactive root shell that logs you in as the root user, providing a shell session with root privileges

**whoami** - Displays the username of the current user who is executing the command
 
***
 
**Definitons**

Parent Directory- 