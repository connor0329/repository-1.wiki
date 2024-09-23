# Deliverables

### **1. Editing the "sshd" config file so you can't SSH into root and showing the "sshd" logs**


EX:

* SSH into "dhcp01-connor"
* Type "sudo vi /etc/ssh/sshd_config
* Edit the file so that "Permit root login" says "no", like this:
<img width="676" alt="image" src="https://github.com/user-attachments/assets/eeded31e-b1b3-4e3b-85e8-583eeb06ace8">

* Type "sudo systemctl restart sshd"
* Exit SSH
* SSH into "dhcp01" as root, Type "ssh root@dhcp01-connor"
* Type "sudo journalctl -u sshd", should look like this 
<img width="468" alt="image" src="https://github.com/user-attachments/assets/16add911-0ece-4721-a80a-20a78a496df0">


### **2. Figure out how to determine what the "root" "user id (uid)" is and show the "uid" in the "sshd" logs**


EX: 

* Type "cat etc/passwd | grep root"
* Keep in mind that the format of the above command is like this, "username:x:uid:gid:comment:home_directory;shell"
* This screenshot shows the root user "uid" is 0 attached to the denied logins: 
<img width="385" alt="image" src="https://github.com/user-attachments/assets/13c5469f-f913-4b9b-9ca2-d1e484ecf3f8">


