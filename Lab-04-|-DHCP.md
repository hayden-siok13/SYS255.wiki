Objective: The objective of our lab this time was to install and configure a DHCP service on our dhcp01.hayden.local vm. 

Completing The Lab:
- The first step that we took in this lab was to launch of ado1-yourname vm. We are using this vm to SSH into our dhcp01 vm. We are doing this as in windows we can copy and paste making it easier to work through the lab. This is also good practice for acting as an administrator and working on other systems remotely. After SShing into our dhcp01 vm we then installed dhcp, we did this using the command sudo yum install dhcp. 
- After installing DHCP using yum we switched to the root user using the command sudo -i. We did this so that we could write in config files for dhcp. Once we were in the root user we used nano or vi to edit the file /etc/dhcp/dhcpd.conf. Once in the file we set the subnet, netmask, router, domain name, and domain-name-servers. 
- After writing and saving our changes to the dchpd.conf file the next step was to start our dhcp service. To start a service in linux you need to use the command systemctl start. So in this case to start our service we used the command systemctl start dchpd. After starting the service we checked it was running properly using the command systemctl status dhcpd.
- Next was to enable the service to start at boot. We need to enable this otherwise the service would not start up again on a reboot or system restart. 
- Now we need to set up and configure the firewall, as the dhcp server will not work until we enable the firewall. To start this we used the command "firewall-cmd --list-all". After doing this we ran a couple of commands, with the first being a command to add the ports associated with dhcp permanently. This was done so that it wouldn't reset when rebooted. The command we used to do this was friewall-cmd --add-service=dhcp --permanent.
- Then we reloaded our firewall to implement our changes and did this by using the command firewall-cmd -reload.
- Then we exited twice to get us out of putty and back to our normal mode. 
- After configuring our dhcp server we went to our WKS01 to set our Ipv4 to obtain the IP address automatically. 

