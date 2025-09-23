In this assignment I had to add multiple users add them to there groups, and make sure that they had the proper permissions for the directories and files that they needed to have access to. 
*** 

This is to create all of the needed users for this assignment It is also for setting there passwords 

***

* sudo useradd -m -s /bin/bash alice 
* sudo useradd -m -s /bin/bash bob 
* sudo useradd -m -s /bin/bash charlie 
* sudo useradd -m -s /bin/bash fred 

***
-m creates a home directory for whatever user it is in the command 
-s /bin/bash sets their default bash shell 
passwd is pretty simple it sets up there password 

***
this is to set all passwords for the users that I have just created 

* sudo passwd alice
* sudo passwd bob
* sudo passwd charlie
* sudo passwd fred 

***

These next commands are for setting up the groups 
charlie bob and fred are all going into the marketing group 

*** 

* sudo usermod -a -G marketing group 
* sudo usermod -a -G marketing charlie 
* sudo usermod -a -G marketing fred 

***
alice still needs to be put into a group so she goes into management 

* sudo usermod -a -G management alice 

-a appends a user to a group, this also doesn't kick them out of any other groups which is nice if you have a user in many different groups -G is what is used to specify what group to put the user in

Now that the users have been made and are all in there proper groups we have to make some directories 

***
the commands create the directory 
* sudo mkdir -p /home/marketing 
* sudo mkdir -p /home/management 

these set ownership 
* sudo chown :marketing /home/management 
* sudo chown :management /home/management

These set perissions for each directory on who can read write and edit 
* sudo chmod 770 /home/marketing
* sudo chmod 770 /home/management
 
Solutions to each problem 
Problem 1 marketing needs access to newproducts.txt

first create the file 
* sudo touch /home/marketing/newproducts.txt
then ownership 
* Sudo chown :marketing /home/marketing/newproducts.txt
then permissions to read write for group
* sudo chmod 660 /home/marketing/newproducts.txt

problem 2: bob and charlie can see only fred can modify 
file ownership to fred 
* sudo chown fred:marketing  /home/marketing/newproducts.txt
permissions to read write for fred, group only read others none 
* sudo chmod 640 /home/marketing/newproducts.txt 

Problem 3 alice can modify but management can have no access.
make file 
* sudo touch /home/management/bobreview.txt
set ownership 
* sudo chown alice:management /home/management/bobreview.txt 
set permissions
* sudo chmod 640 /home/management/bobreview.txt 