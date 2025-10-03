VMs are being bombed Saturday 
***
Schema fancy word for plan (think scheme)
Attributes change (things we input)
Definition does not change (things that are always present) 

OU stands for organizational Unit 
OU - is not just a label, it is part of the overall structure of the directory 
Forest is a kind of jurisdiction can have multiple domains in the same forest 
if parent child relationship for domains parent comes last 
so if Champlain.edu is a domain, then liberary.Champlain.edu is the child of the parent Champlain 
***
every domain in a forest regardless of sub domain or not MUST HAVE A DOMAIN ADMIN 
AND EVERY FOREST HAS 1 ENTERPRISE ADMIN 
***
Domain level 
-computers 
-users
-DC OU 
---SYS 255 OU
-----computers OU 
-----Users OU
-----Groups OU


*** 

group policy objects GPO's are assigned to OUs that contain users or computers in them. 

GPOs are applied with Computer settings 

***

In every AD Domain there are two default GPOs 

Default domain policy 
affects every object in the domain 

Group policy management GUI edits group policy on a server to apply to other machines.

gpedit: edits gp policy 
gpresults: display gp policy 

***

Folders that are normal are containers

Folders with little boxes are OUs

1. build local vm on own home hardware, install all local hardware make our system again. 
2. do a bunch more snapshots 


***

dig is a command for dns lookup for Linux 
have to enable icmpv4 on inbound and outbound for firewall on wks for something 


DHCP assigns IP and protocols from a DHCP server 

Broadcast is across the whole subnet. 
unicast is a one to one 

chmod change mode or permission 
chown changes owner permission 
port 67 is server 
port 68 is client 
