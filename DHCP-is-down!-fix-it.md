# DHCP is down 
***

Our DHCP server has been stolen and we have to find and a solution! 

***

- First and for most we need to make sure our workstation has a static IP for the time being so we are able to use it
- next we need to go onto our ad and go to our server manager servers tab 
***
We now have to make out fs01 a dhcp server for the time being

> - Go to server manager > manage > Add Roles and Features > server selection, select your fs01 > Server Roles check "DHCP Server" so we can install it. then install 

VERY IMPORTANT STEP
- Install DHCP Server tools on AD server though features via Add Roles and Features 

If done correctly your Server Manager should now look like this. 

<img width="630" height="347" alt="{C41E341A-6D91-400A-879A-75CEF7CB51D4}" src="https://github.com/user-attachments/assets/499d615d-34a8-4924-bb14-fc26d2979914" />

*** 
- Now that DHCP is installed and we have the tools to manage the, we are going to go onto our fs02 and open PowerShell

[This is a guide to set up the DHCP](https://learn.microsoft.com/en-us/windows-server/networking/technologies/dhcp/quickstart-install-configure-dhcp-server?tabs=powershell)





