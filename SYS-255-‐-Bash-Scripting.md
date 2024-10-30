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


### **5. Creating a Bash script**

Bash scripts are text files containing a series of commands for the bash shell, allowing you to automate tasks by running the script

EX:

* Type "sudo vi info.sh"
* Within that file type:
<img width="268" alt="image" src="https://github.com/user-attachments/assets/c1626e3c-be81-4e5a-9cb6-ab5d1cc07c6b">


### **6. Using "bash" to execute the "info.sh" bash script*

The "bash" command is used to execute a Bash script file

EX:

* Type "bash info.sh" (file just previously created in the prior step)
* Output should look like this:
<img width="709" alt="image" src="https://github.com/user-attachments/assets/5b76ea78-00c6-42e4-b1f7-c9ede60838d1">


### **7. Changing the file permissions for "info.sh" to executable (x) for the current user**

In order to execute a file, the file must have the executable flag set (x)

EX:

* Type "chmod +x info.sh" to change the file permissions to executable (x)
* The call to the script must be prepended with ./ in order to execute
* Type "./info.sh" 
<img width="711" alt="image" src="https://github.com/user-attachments/assets/28a1a614-1c3a-464e-a81e-3f548262db59">


### **8. Using a parsing script with the "/etc/group" file **

A parsing script reads and analyzes data or text to extract specific information or convert it into a usable format

EX:

* Type "awk -F '[:]' '{ print "group:" $1, " groupid:" $3 " members: " $4 }' /etc/group"
<img width="717" alt="image" src="https://github.com/user-attachments/assets/0f9ff1ac-b3c3-4444-96ac-38c07ed5c249">

* The way this parsing script works is it grabs and displays the 1st, 3rd, and 4th fields ("$1, $3, $4" ) from the /etc/group file
* If you "cat" the "/etc/group" file you can see that the 1st field is the "group", the 3rd is the "uid", and the 4th is the "members"
<img width="379" alt="image" src="https://github.com/user-attachments/assets/34f8e72a-9426-43ce-b51f-6fd33566a9f2">


### **9. **

# Important things to remember 

$ history - shows a list of previously entered commands in the terminal


