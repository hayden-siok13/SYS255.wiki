# Apache Installation
## First Step
- Make sure the httpd repository is up to date using the command `yum update httpd`.
## Second Step
- Install httpd using the command `yum install httpd`.
### Things to Note
- When running these commands you will need either an elevated account or to run the commands using sudo.
- For the `yum update` and `yum install` commands to work your system will need to be properly configured and have access to the internet.
- If the commands are not working make sure your system can ping 8.8.8.8
# Firewall Configuration
## First Step
- Adding the services or ports that you want to use to the firewall can be done with the command   
`firewall-cmd --permanent --add-service=desired_service/port`
## Second Step
- After adding all of the desired ports and services the firewall must be reloaded with the command   
`firewall-cmd --reload`.
### Things to Note
- When running these commands you will need either an elevated account or to run the commands using sudo.
- Services are added by simply typing http or https after the equal sign.
-ports are added by putting the port number and routing protocol, such as 80/tcp.  
# Checking the Web Server
- After downloading apache and configuring the firewall the apache server must be started. It can be started using the command `systemctl start httpd`.
- After starting the web server the status can be checked by running the command `systemctl status httpd`.
### Things to Note
- These commands are the same as all of the ones above and need either an elevated user or to run the commands using sudo.
- To stop the web server use the command `systemctl stop httpd`.
- To restart the server use the command `systemctl restart httpd`.
- When making configuration changes Apache can be reloaded without dropping connections using the command   
`systemctl reload httpd`.
- To disable Apache from starting on boot then use the command `systemctl disable httpd`.
- To re-enable the service to start up on boot use the command `systemctl enable httpd`.