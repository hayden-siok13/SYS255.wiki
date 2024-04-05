# Breakdown on Domain Joining a Linux System
## First Step
- Install realmd using the command `sudo yum install -y realmd samba samba-common oddjob oddjob-mkhomedir sssd`
- This will install realmd allowing for the realmd command to be used to join the desired domain
## Second Step
- To join a domain use the command `realm join --user=your-domain-adminusername@yourdomain.local yourdomain.local`
- This will use the user admin account you input to join to the desired domain that you put for the domain at the end. After running the command you will be asked to input the admin user's password to join the domain
## Third Step
- To check if the system has properly joined the desired domain the command `realm list` can be run.
- This command will list the the realm-name and the domain-name that the system is connected to.