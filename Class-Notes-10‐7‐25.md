# Notes From Joes lecture today 

***

### Windows Server Core 

***

Smaller Footprint 

> - Fewer resources needed 512MB RAM will work 
> - Less Code == Less Vulnerabilities 
> - Windows CLI for Automation 
> - Faster reboot As fast as Linux  

Removes nearly all interactive GUI elements 

Stress remote management 

Can do nearly all the same things as a full fledged Server 2019 GUI can 

*** 

### UNC Universal Naming Convention Path 

Ways to switch boxes 

> - SSH 
> - Telnet 
> - SMB 

NEW protocol SMB 
TCP is secure it is on port 22 
- Anything secure is on a 22 port 
- There are 65535 ports x2

UNC -> SMB makes a make believe file structure so different OS can communicate 
> - Uses Port TCP 445
> - Format uses two \ \ ___ Share name

- FTP uses TCP ports 20, 21

Linux version of SMB is Samba 

It is not a complex protocol 


