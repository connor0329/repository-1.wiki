# What we did in this lab 

### **1. SSH into web01 via wks02**

EX:

* Type "ssh connor@web01-connor"


### **2. Path Environment Variable**

Tells your Bash interpreter which directories to scan for to applications that match your command 

EX

* If your run a command like "ls" it will scan throughout the below picture's list of directories to find the executable for "ls"
<img width="389" alt="image" src="https://github.com/user-attachments/assets/db1864d7-980a-48d7-8b50-906b167252f3">

* These list of directories are from the root user and change based off the user

### **3. Environment Variables**

Settings that store information about your system and software, which application use to function properly

EX:

* The "Path" variable tells the system where to find programs, so you can type python like "ls", as exampled in step 2, instead of specifying its full installation path
* Type "env" to show all environment variables:
<img width="840" alt="image" src="https://github.com/user-attachments/assets/dd163bb1-4a9e-40bb-a0f8-e6d326e1ec11">


### **4. Showing the list of directories changes for "$PATH" based on who the current user is (EX: root, connor, ect.)**

The list of directories in the "PATH" changes based on the user because each user can have different programs installed or custom paths set up

EX:

* The system maintains separate "PATH" settings for each user, so users (like root or connor) can have their own directories to run specific programs without affecting others
* Heres an example of "$PATH" as user connor (You can compare this to photo for Step 2 and see the difference):
<img width="639" alt="image" src="https://github.com/user-attachments/assets/5303bb87-419d-4272-adaa-1bd9cd5682d5">


### **5. **



# Important things to remember 

$ history - shows a list of previously entered commands in the terminal


