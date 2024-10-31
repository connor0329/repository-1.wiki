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


### **9. Brace Expansion**

Using braces ({}) you create multiple directories within a directory

EX:

* Type "mkdir -p bashstuff/{dira,dirb,dirc}/sub1/sub2"
* Type "tree bashstff/" to get the output of the previous command
<img width="480" alt="image" src="https://github.com/user-attachments/assets/ebe2e5d5-47e6-41b4-8c29-317783afa071">

* As you can see the initial command made the directory "bashstuff", then made the directories, "dira, dird, and dirc" within "bashstuff", and lasty made the directories "sub1 and sub2" within each the "dira, dirb, and dirc"


### **10. Loops**

Loops are programming structures that repeat a set of instructions until a specific condition is met

EX:

* Type "for i in $(seq 1 10); do echo num:$i; done"
<img width="488" alt="image" src="https://github.com/user-attachments/assets/bfa3838a-1ce8-4184-92e0-471abf4cc4cf">

* The way this loop works is for every number 1-10 ("for i in $(seq 1 10);") write out num: ("do echo num:") followed by the number of the sequence the loop is currently on ("num:$i")


### **11. **



# Important Information in the Lab

# Deliverables

### **4. **

* Type "sudo vi nslu.sh"
* Fill out the script like this:
<img width="370" alt="image" src="https://github.com/user-attachments/assets/4a83358e-d2ac-4364-8adf-ca06c2f4c6f2">

* The way it works is it uses Same "for loop" as in "Step 10", if the ping results as an error ("if ping -c 1 10.0.5.$i | grep -q error;") it will do nothing and move onto the next number in the loop ("then :"), but if it doesn't return an error than it will perform an nslookup on that same IP ("else nslookup 10.0.5..$i") then move onto the next number in the loop ('fi")

### **5. Creating a bash script that will ask for user input on "nmap parameters"  and then execute those parameters after nmap is installed on the "10.0.5.0/24" network**

* Type "sudo dnf install nmap"
* Type sudo vi nmap_script.sh
* Fill out the script like this
<img width="448" alt="image" src="https://github.com/user-attachments/assets/7a47fbbb-3a3c-406f-bf88-708765893e99">

* The way this script works is, once its executed, it asks the user the parameters they'd like to use (echo "Enter the Nmap paramters:"), then it assigns the users output to the variable "nmap_params" ("read nmap_params"), and then it uses that variable to then perform any type of nmap on the 10.0.5.0/24 network ("nmap $nmap_params 10.0.5.0/24")


# Important things to remember 

$ history - shows a list of previously entered commands in the terminal


