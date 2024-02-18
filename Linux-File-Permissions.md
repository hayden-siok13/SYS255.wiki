Objective: The objective of this lab was to help give us a better understanding of Linux and how Linux files and permissions work. 

Completing the lab:
- The first steps we took to complete this lab were to set up some users and groups on our DHCP machine.
     - To add users, use the command _adduser USERNAME_
     - To set the user's pass word use the command _passwd USERNAME_. Hitting enter should pull up a prompt asking for the password, following which you enter the desired password twice to set the password for the user
     - We created users Alice, Bob, and Fred.
     -Side note: If the user will need wheel privileges, on centos wheel users have sudo privileges, it can be given with the command _usermod -aG wheel USERNAME_.  

- After creating our users we then had to create groups to assign our users too.
     - Creating a group can be done by using the groupadd command. If not in root user or have do not have wheel privilege then you must use sudo. 
     - _sudo groupadd NAME-OF-THE-GROUP_   

- Once we had our users and groups we then made directories corresponding to each of the groups. 
     - Directories can be added with the command _mkdir /DIRECTORY-NAME_.
     - Side note: Be careful of what directory you are in as the new directory will be made on the one you are currently pathed into.   

- All of the previous steps then came together with us needing to assign users to groups and groups and users to text files. We also had to change what privileges the groups and other had. 
     - Assigning a user to a group can be done using the command _usermod -aG GROUP-NAME USERNAME_
     - After adding users to their respective groups we then had to make certain users the owners of the text files we created along with adding groups to the text files and directories.
     - To change the owner of the text file I used the chown command, which is used like so: _chown USERNAME FILE-NAME_.
     - Groups can also be added to text files using the chown command: _chown :GROUP_NAME FILE-NAME_.
     - Side note: when using chown users and groups can be assigned simultaneously using the command as shown: _chown USERNAME:GROUP-NAME FILE-NAME_.
     - The chown command can also be used to add groups to directories by using it the same way as when just adding a group. The only difference would be using the directory name instead of the file name.   

- Now that we have our groups properly assigned and the respectively owners of the text files assigned we need to edit the privileges of everyone so that they have what we desire.
     - To change the privilege of a text file the chmod command is used. The chmod command can be used like so: _chmod u+rwx FILE-NAME_.
     - When using the chmod command you can use either u,g,o to specify whether you want to change the privileges for the user, group, or other. 
     - For the rwx part designates what is either being added with a + or taken away using a - symbol.
     - The rwx stands for read, write, and execute. The priveleges can be aded or taken away using the chmod command.



