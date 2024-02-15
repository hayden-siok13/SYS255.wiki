Objective: The objective of our first lab is to take our first steps towards building a small enterprise network and will serve as the foundation for future labs. This environment will be very similar to a VMWare workstation but allows for remote access. Our main goals of this lab are to become familiar with the lab environment, configuring our own firewall that separates your student local area network from the other students in the class, configure a single Windows 10 Workstation to communicate with the Internet.

Completing the lab:
- The first thing that we did was navigated to our fw01 VM and modified the setting to have the first network adapter assigned to WAN and the second assigned to LAN-hayden.siok network. This essentially "cabled" my firewall VM's 2x network adapters. After doing that I proceeded to power on my fw01 VM, once it was up and running I assigned interfaces to the appropriate network and configured the IP addresses for each interface. The WAN was setup to be associated with the first interface and the LAN was setup to be associated with the second. In our VM terminal I selected option 1 and choose to not configure VLANS. From their I changed the WAN and LAN interface names to em0 and em1. The next step was to set up the interface IP addresses which I did by doing the following steps:
- Select 2 to Set interface IP Address
- Select 1 again to pick the WAN interface
- Do not use DHCP for the WAN IPv4B address
- You are using a 24 bit subnet mask
- For the WAN, your upstream gateway is 10.0.17.2
- Use the gateway as your IPv4 name server as well
- We will not be using IPv6, respond no when asked about DHCP.
- Press <ENTER> to bypass IPv6 configuration
- When asked about HTTP for the GUI, respond no (we want to use secure https)
- Select 2 again to configure the other Interface's IP Address
- Select 2 to pick the LAN interface
- We are not using DHCP
- Your LAN IP Address is 10.0.5.2.  This is the same for every student.
- You are using a 24 bit subnet mask
- You do not have an upstream LAN gateway (you are the gateway for the LAN).  Press <ENTER>
- No DHCP
- Press <ENTER> to bypass IPv6 configuration
- Do not enable a LAN DHCP Server
- Do not revert to HTTP
- After doing that I went back into vSphere to change the name of my windows 10 workstation. This was done by launching the VM opening file explorer right clicking on this pc, the clicking properties, then change settings, finally clicking change next to "To rename this computer...". Once at the pop up to change the computer name I changed the name to wks01-hayden. After doing this I then created a new admin account using the lusrmgr.msc windows application. After creating a admin account I then went to settings to change the DNS server address. After doing this I had to navigate to fw01's IP LAN IP address and bypass any certificate warning. In my windows VM we opened a web browser and put in the IP address for my web server. That brought up my pfsense page where I proceeded to login using my credentials. - Once logged in we set up our pfsense,skipping over the wizard and leaving the setting checked to override the DNS server on PPP/WAN. Then I followed these steps to finish configuring my pfsense:
- System Wizard: General Information
Hostname: fw1-yourfirstname
Domain: yourfirstname.local
Primary DNS: 8.8.8.8
System Wizard:  Configure WAN Interface
RFC1918 Networks:  Uncheck "Block private networks from entering via WAN"
System / User Manager:  Set Root Password
Up to you. If you set it, then you need to remember it!
- Once everything was finished being set up I pinged champlain.edu from my command terminal VM, then in my windows VM I used PowerShell to run some commands. Finally I navigated to champlain's website through a chrome browser in my windows VM, and used tracert against champlain.edu with a maximum of three hops. 

