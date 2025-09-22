#SSH 

***
I will be securing SSH ad making sure that nobody can SSH into root and log into it.
***

The first thing I have to do to secure SSH. Is to prohibit the log in of root. In order to do this you have to prohibit the log in via the ssh_config file
Do the following commands in order to be able to edit the file 

* sudo -i 
* vi /etc/ssh/sshd.config
(In this file set the following to no) 
* PermitRootLogin :no

<img width="148" height="81" alt="image" src="https://github.com/user-attachments/assets/bca5a7bb-1c4b-428c-9f4e-f32e36b45d9c" />

Now you should not be able to log into root over ssh

Difference between 
/var/log/btmp and journalctl -u sshd

/var/log/btmp is binary and it exclusively records failed login attempts from anywhere on the services or system. It cannot be read unless you use the command lastb. It also only shows the failed login attempts, so it is good if you only need to see failed logins however otherwise it is not the best. Journalctl -u sshd tells you everything about the login attempts so it is much better for seeing everything about the login attempts and why they went wrong. This can be useful for any troubleshooting with passwords or accounts I believe.

