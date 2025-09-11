#Linux Configuration 

***

In this Lab I will be configuring Linux and making sure it is properly set up with users and services.

*** 

First thing we need to do is create a user and add it to the wheel group which is the equivalent of the adman group. 

Here are the following commands for adding the user 

* sudo useradd -m username
* sudo passwd username
* sudo usermod -aG wheel username

after this make sure to switch to this user using the command 

su elijah-adm 

after this we can set the hostname 

sudo hostnameclt set-hostname [name]

It is not to hard 

***

then we can set up the network configurations I just used commands for this 

* sudo nmcli con mod ens18 ipv4.addresses 10.0.5.3/24
* sudo nmcli con mod ens18 ipv4.gateway 10.0.5.2
* sudo nmcli con mod ens18 ipv4.dns "10.0.5.5"
* sudo nmcli con mod ens18 ipv4.dns-search elijah.local 
* sudo nmcli con mod ens18 ipv4.method manual

after that to make sure you did it correctly 

* ping google.com 
* ping fw01-elijah 
* pint ad01-elijah 

this will ensure you did it properly if you didn't best of luck troubleshooting after this we need to create a new A record and PTR record on our AD 
Same way we did in the last lab. 

After that is done I have to go to my windows workstation and use the SSH command in order to remote into my box 

this command is ssh elijah-adm@dhcp01-elijah 

after this simply add your password adn you are into your box.

*** 

