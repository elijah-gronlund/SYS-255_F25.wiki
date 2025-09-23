In this assignment I had to add multiple users add them to there groups, and make sure that they had the proper permissions for the directories and files that they needed to have access to. 
*** 

This is to create all of the needed users for this assignment It is also for setting there passwords 

* sudo useradd -m -s /bin/bash alice 
* sudo useradd -m -s /bin/bash bob 
* sudo useradd -m -s /bin/bash charlie 
* sudo useradd -m -s /bin/bash fred 

-m creates a home directory for whatever user it is in the command 
-s /bin/bash sets their default bash shell 
passwd is pretty simple it sets up there password 

this is to set all passwords for the users that I have just created 
* sudo passwd alice
* sudo passwd bob
* sudo passwd charlie
* sudo passwd fred 

These next commands are for setting up the groups 
charlie bob and fred are all going into the marketing group 

* sudo usermod -a -G marketing group 
* sudo usermod -a -G marketing charlie 
* sudo usermod -a -G marketing fred 

alice still needs to be put into a group so she goes into management 

sudo usermod -a -G management alice 

-a appends 
