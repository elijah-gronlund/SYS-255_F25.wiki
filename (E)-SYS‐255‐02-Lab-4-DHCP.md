# Lab 4

***
### In this Lab I will configure and install and configure DHCP on my Linux box by SSH into it from putty this will be good practice because I have never worked with DHCP before

***
## PuTTy 
***

First thing I did was turn off IE Enhance Security Configuration through Server Manager on the AD01 before downloading PuTTY

Then I opened internet explorer through file explorer programs file. then downloaded and opened putty, after that linkup and SSH into your machine suing port 22 

Then I had to download Firefox in order to be able to access canvas 

Once I did that I got started with setting up DHCP 

***
## DHCP 
***

first we have to make sure everything is up to date with the command 

(make sure you have used sudo -i to get elevated permissions)

* sudo yum update -y

(then we can install dhcp once this is complete with the command )

* sudo install dhcp-server -y


after this is complete we need to configure the file so enter the following commands to enter the text editor vim 
* cd /etc/dhcp 
* vi dhcp.conf

After everything is entered correctly press escape 

* then type ":wq" in order to save and quite. If you ever just want to quite without saving type ":q"

Once configuration is done you can double check it with the command 

* cat /etc/dhcp/dhcp.conf

It should look like the following 

<img width="422" height="231" alt="image" src="https://github.com/user-attachments/assets/743fac0b-fcc3-44b4-94c7-faa2ffe810d5" />

***

Now that everything is configured properly we need to start the DHCP service! After we start it we need to check it to, run the following two commands 

* systemctl start dhcpd
* systemctl status dhcpd

Now we have to enable DHCP 

* systemctl enable dhcpd 

***
## Firewall

Once this step is complete we must configure the firewall to allow in and out requests. We also have to set DHCP as a permanent service. 

***
* firewall-cmd --list-all
* firewall-cmd --add-service=dhcp --permanent 
* firewall-cmd --reload 
* firewall-cmd --list-all 


This list of commands does three things.
- The first and last command list all of the firewalls active information.
- The second command adds the service of DHCP permanently so it will be there upon every restart 
- The third command simply reloads the firewall so when we look for all the knew information we will be able to now see DHCP 
***
Now type exit to get out of the directory and exit again to get out of putty 
*** 
## Wks
***
Log into your workstation as a privileged user, Then go to network settings =, network adapter, properties, IPv4, then change it to "Obtain IP address automatically" also change the DNS so it is "Obtain DNS server automatically" Then you are all done, I hope it works. 

***
## New 

I never new how to set the lease time Until I had some help from Jacob Greely 
The commands to set lease time are 
* default-lease-time 3600;
* max-lease-time 14400;