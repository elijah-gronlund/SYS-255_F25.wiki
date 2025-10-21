# Step one configuring the box 

***

- In this lab I will be setting up a web page using Apache as well as configuring the new box and connecting it to my current VM's

***

### Step one Set up

- First I checked the hardware to make sure it was on the LAN it was not so I had to add a network driver and connect it 
- Then I need to add a new user and give them admin privilege's
- `sudo useradd elijah-adm`
- `sudo passwd elijah-adm`
- `sudo usermod -aG wheel elijah-adm`
- once this is complete I switched to that user and named the host machine
- `sudo hostnamectl set-hostname web01-elijah`

*** 

Once that is all done I have to set up the network.

Using the command `nmtui` as a root user or elevated user to root I can edit the configs to the correct information.

<img width="772" height="656" alt="image" src="https://github.com/user-attachments/assets/5a079e63-b3ed-4a6f-bef4-6212cfe33a18" />


- Once this is done restart the system in order for it to take effect. 

* `systemctl restart network`

You can check to make sure the configs are right by installing and using `ifconfig`

- ifconfig is part of the net-tools package so in order to use it we must intall net-tools

`sudo dnf install net-tools`



***

* Make sure not to follow the steps for lab two under "DNS and DNS Record Setup" I found Savanah C has a very good documentation for this. [Lab-02](https://github.com/savannahc502/SavC-TechJournal-SYS255/wiki/Week-2%3A-ADDS-%28Active-Directory-Domain-Services%29#procedure-of-lab-02--server-2019-adds-and-dns)

- Now to test and make sure everything is working properly use the following commands while SSH into web01 from the ad. 

In order to check it works we must install and use nslookup it is apart of the bind-utils package

`sudo dnf install bind-utils`

* `nslookup 10.0.5.10 | grep name`
* `ping -c1 champlain.edu | grep packet`

<img width="449" height="128" alt="Screenshot 2025-10-20 222254" src="https://github.com/user-attachments/assets/9b64be4b-abaf-4d61-9f9a-1ac96cbf4e67" />

***

After this we need to add some ports to our firewall so we are able to access the Webserver 

Still while SSH into the Web01 

- `sudo -i`
- `yum update`
- `yum install httpd`

* once it is installed run these commands  to add the ports to our firewall. 
* I learned this from the following links 

[Configuring Firewall to Allow Incoming DHCP Requests](https://github.com/savannahc502/SavC-TechJournal-SYS255/wiki/Week-4%3A-DHCP#configuring-firewall-to-allow-incoming-dhcp-requests)

[Oracle: 15.2 Installing the Apache HTTP Server](https://docs.oracle.com/en/operating-systems/oracle-linux/6/admin/install-apache.html)

[RackSpace: Open ports in the Linux firewall to access POP and IMAP mail servers](https://docs.rackspace.com/docs/open-ports-in-the-linux-firewall-to-access-pop-and-imap-mail-servers)

[LinuxConfig: How to open http port 80 in Redhat Linux using firewall-cmd](https://linuxconfig.org/how-to-open-http-port-80-on-redhat-7-linux-using-firewall-cmd)

- `firewall-cmd --add-port=80/tcp --permanent`
- `firewall-cmd --add-port=443/tcp --permanent`
- `firewall-cmd --reload`

No we have to enable the service so we can use it (need to be in sudo -i)

- `systemctl enable httpd`
- `systemctl start httpd`
- `or systemctl restart httpd`

<img width="312" height="222" alt="Screenshot 2025-10-21 005752" src="https://github.com/user-attachments/assets/17d8f3fb-0244-4165-90a2-8ae4b49d521d" />

- Now that that is complete we should be able to access our webserver from our wks via its hostname 

<img width="409" height="220" alt="Screenshot 2025-10-21 114501" src="https://github.com/user-attachments/assets/00a592af-5e29-443b-93be-3b12004f7241" />

***

### Modify our Apache Web Page 

- First read the message for the administrator 
- `ls /var/www/html`
- `cat /etc/httpd/conf.d/welcome.conf`

- Once you read the file comment it all out 

<img width="868" height="518" alt="image" src="https://github.com/user-attachments/assets/2ab3bb72-13fe-4244-ba85-baaf2b221f4c" />


- Then run the following commands to create a homepage for out web page

- `cd /var/www/html`
- `vi /var/www/html/index.html`

<img width="629" height="227" alt="image" src="https://github.com/user-attachments/assets/deed5829-1454-4091-97a5-3752cf8eb092" />

- Now your webpage should look like this 

<img width="686" height="235" alt="Screenshot 2025-10-21 121504" src="https://github.com/user-attachments/assets/0ba1174a-584b-48b7-86f5-16ffe7540088" />

***
# PHP scripting  

- First we have to install PHP

- `cd /var/www/html`
- `yum install -y php`
- `systemctl restart httpd`

Then in from the `cd /var/www/html` directory run the command `vi /var/www/html/index.php` 

<img width="548" height="174" alt="Screenshot 2025-10-21 135237" src="https://github.com/user-attachments/assets/f39179b9-88f1-4d32-9b57-71e24efe329c" />

That is what I put in my file and it showed the following on my web page 

<img width="387" height="294" alt="Screenshot 2025-10-21 134758" src="https://github.com/user-attachments/assets/1f9175fb-68cf-4432-b0aa-a38787e204b3" />

***

# Linux Domain Join. 

- I struggled a lot on this as well as many other students However I had a huge amount of Help from [Owen Kelly](https://github.com/owenkelly14/SYS255/wiki/Linux-Domain-Join)

First run the following command 
- `sudo yum install -y realmd samba samba-common oddjob oddjob-mkhomedir sssd`

- I Tried to use the original domain join command `realm join --user=your-domain-admin-username@yourdomain.local yourdomain.local`

- However it did not work for me and I got an error. Thanks to my peers who previously troubleshooted the issue and documented it I found out that the issue is in a Kerberos file 

- To join my realm I needed to do the following command 

- `vi /etc/krb5.conf` 

<img width="827" height="581" alt="Screenshot 2025-10-21 135429" src="https://github.com/user-attachments/assets/ffe84519-5a5f-4223-a5a9-38e45ba26317" />


- once you have completed the configs and everything looks like the above screen shot then you should be able to join the real using the following command 

- `realm join --verbose --user=elijah.gronlund-dom@ELIJAH.LOCAL elijah.local`

* If this does not work then you may need to check case sensitivity. To check if it works use the command `realm list`

- And look on the AD to make sure that WEB01 is in the Domain 

<img width="333" height="306" alt="Screenshot 2025-10-21 135937" src="https://github.com/user-attachments/assets/4e9a13dc-741c-4f66-9cb8-a10ec75faebd" />

Then you are all done!

Deliverable 9

[Configuring Firewall to Allow Incoming DHCP Requests](https://github.com/savannahc502/SavC-TechJournal-SYS255/wiki/Week-4%3A-DHCP#configuring-firewall-to-allow-incoming-dhcp-requests)

[Oracle: 15.2 Installing the Apache HTTP Server](https://docs.oracle.com/en/operating-systems/oracle-linux/6/admin/install-apache.html)

[RackSpace: Open ports in the Linux firewall to access POP and IMAP mail servers](https://docs.rackspace.com/docs/open-ports-in-the-linux-firewall-to-access-pop-and-imap-mail-servers)

[LinuxConfig: How to open http port 80 in Redhat Linux using firewall-cmd](https://linuxconfig.org/how-to-open-http-port-80-on-redhat-7-linux-using-firewall-cmd)




