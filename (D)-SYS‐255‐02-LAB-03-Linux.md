#Linux Configuration 

***

In this Lab I will be configuring Linux and making sure it is properly set up with users and services.

*** 

First thing we need to do is create a user and add it to the wheel group which is the equivalent of the adman group. 

Here are the following commands for adding the user 

* sudo useradd -m elijah-adm
* sudo passwd elijah-adm
* sudo usermod -aG wheel elijah-adm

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

***
You can also do it the normal proper way via nmuti
from here select edit connection 
then change the ipv4 address to manual
Set the IP, default gateway, DNS, Subnet Mask and make sure to search for your domain. 
then make sure your hostname is set
then use the command systemctl restart network 
then you should be all set


after that to make sure you did it correctly 

* ping google.com 
* ping fw01-elijah 
* pint ad01-elijah 

this will ensure you did it properly if you didn't best of luck troubleshooting after 

***

Once your network is connected we need to create a new A record and PTR record on our AD 
Same way we did in the last lab. 

After that is done go to the windows workstation and use the SSH command in order to remote into my box and check its history!

this command is ssh elijah-adm@dhcp01-elijah 

after this simply add your password adn you are into your box.

From here use the command 

* history | head -n 10 

This command will display the first ten commands that you used. 

Some other useful commands are ones like 

* ls -la
* ls .bash_history
* cat .bash_history 

this first command will list out hidden files in whatever directory you are in.
The next two commands are used to display your bash history which has positive and negative connotations 

*** 

Some there commands of note that I think are important or are just interesting commands are the following 

* Use the **history | head -n 10** command to list out the previous 10 commands in the system.
* **_ls -la ~_** Lists the hidden files of the home directory
* **ls.bash_history** Lists the .bash_history file name.
* **cat .bash_history** Lists the context of the .bash_history file.
* **history -c && history -w** Clears the current session's history and rewrites it.
* **rm ~/.bash.history.** Removes the user's entire home bash file.
* **rmdir** Removes the given directory
* **df** Displays disk space information from the files
* **kill** Will stop a process immediately.
* **alias** Used to replace a word with another string (like creating your own shortcuts in Linux)
* **fortune** Shows silly fortunes for you, at random.
* **lsblk** Shows a tree structure of the available devices on the system.
* **mount** Attaches a file system or device to a directory in the Linux file hierarchy.
* **pwd** Shows the current directory
* **cd** Changes the directory. When using this command, you navigate up to different * directories.
* **cd /home or _cd ~_** Brings you to the home directory
* **cd ..** Brings you to the parent directory relative to where you are in the directory structure.
* **ls -l** Lists information about the files and directories in the current directory.
* **man hier** Displays the manual for the file hierarchies and directories, and their purposes.
* **man** Displays the manual page for a given command (follow man with the name of the command you want to learn more about).
* **mkdir** Makes a new directory.
* **yum install** will install a packet that you tell the PowerShell to install.
* **sudo Superuser do,** elevates permissions of the user as a "one time" thing.
* **groups** Shows the groups that the current user is a member of.
* **sudo -i** Allows you to act as the root user for a longer amount of time
* **exit** Logouts of the current user.
* **whoami** Displays current user.

Most useful command 

* **sudo ip addr show** This command shows your current network configurations 

Credit for Linux commands to :Savannahc502 GitHub and Jaccob-greely GitHub 
As well as simple google searches 
