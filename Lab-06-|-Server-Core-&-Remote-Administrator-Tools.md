# Objective
- The objective of this lab was to setup a Windows Core Server machine to act as a file server. We used the command line to perform local tasks such as changing the IP address, serer name, hostname, etc. 
- Our other objective was to connect the new server FS01 from AD02 using RSAT and adding File Services.
# Completing The Lab
## Configuring Windows Core Server
- The first steps we took in the lab were to configure our new Windows Core Server to have the proper information for our networks. We did this using the sconfig command.
- Through the sconfig pop up we configured the hostname, domain, IP address, gateway, and DNS IP's. 
- When joining the domain you must login with you -adm account when asked to properly join the server to the domain.
## Using RSAT to Manage FS01 from AD02
- Access AD02 logging in with -adm user.
- Once on AD02 in Server Manager use the ADD Roles and Features Wizard to add a file server. Check File Service Tools and File Server Resource Manager Tools in the drop down from File Services Tools.
- After having done that go to All Servers and left click, selecting to Add Servers