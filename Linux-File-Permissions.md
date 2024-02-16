Objective: The objective of this lab was to help give us a better understanding of Linux and how Linux files and permissions work. 

Completing the lab:
- The first steps we took to complete this lab were to set up some users and groups on our DHCP machine.
     - To add users, use the command _adduser USERNAME_
     - To set the user's pass word use the command _passwd USERNAME_. Hitting enter should pull up a prompt asking for the password, following which you enter the desired password twice to set the password for the user
     - We created users Alice, Bob, and Fred.
     -Side note: If the user will need wheel privileges, on centos wheel users have sudo privileges, it can be given with the command _usermod -aG wheel USERNAME_.  

- After creating our users we then had to create groups to assign our users too.
     - Creating a group can be done by using the groupadd command. If not in root user or have do not have wheel privilege then you must use sudo. 
     -_sudo groupadd NAME-OF-THE-GROUP_   

-Once we had our users and groups we then made directories corresponding to each of the groups. 
     -Directories can be added with the command _mkdir /DIRECTORY-NAME_.
     -Side note: Be careful of what directory you are in as the new directory will be made on the one you are currently pathed into.   

-All of the previous steps then came together with us needing to assign users to groups and groups and users to text files. We also had to change what privileges the groups and other had. 
     -Assigning a user to a group can be done using the command 



