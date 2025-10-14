In this lab we are adding and configuring a new box, this box will be a File share for my domain and it will help to keep me organized.

***

# Lab Server Core & Remote Administrator Tools

***
### First steps

> - First Make sure that you have the proper network configurations Its on the LAN and its using e1000.
> - Then log into the Admin account and reset the administrator password
> - Set up the network configurations
* If you run into an error 83, about a failure to release DHCP when you set DNS follow this [Video Guide](https://www.youtube.com/watch?app=desktop&v=Gm-jE_4E7Y0) it covers the issue.

After this domain Join the Box Pretty simple

<img width="603" height="371" alt="image" src="https://github.com/user-attachments/assets/3d19c97d-a6f4-4d2d-97ac-f4e610458e03" />

*** 

### Next Steps

***

* We need to install file service resource manager tools So we can manage our file services 

<img width="485" height="448" alt="image" src="https://github.com/user-attachments/assets/748429f6-ce15-496c-8efc-40bf9a906945" />

* Once that has finished installing then we need to add a server to our server manager 

<img width="727" height="510" alt="image" src="https://github.com/user-attachments/assets/805256a4-6a5b-4653-9e3a-b23c3bfc83c7" />


* Once this is complete and it is connected right click on it and go to `add roles and features`

<img width="501" height="451" alt="image" src="https://github.com/user-attachments/assets/61a15c94-b307-499e-b87c-1de1f2584d27" />

* add File Service Resource manager

*** 

### Setting up a new group 

* Navigate to Active Directory Users and Computers
> - Right click on the domain go to New > organizational Unit name it SYS-255
> - then create three other organizational unit, users, computers, and groups, 
> - In groups create a folder called Sales-Users 
> - In users create two accounts alice and, bob 
> - Then put alice as a member of Sales-Users


***

* Once that is done go to you FS and navigate to the command line 
* Then run the following command 


`netsh advfirewall firewall set rule group=”Remote File Server Resource Manager Management” new enable=yes`

* Now navigate to your AD go to Services and go to File Server Resource Management, To verify everything is correct.

<img width="695" height="504" alt="image" src="https://github.com/user-attachments/assets/380f4c64-50d9-4116-ad72-687f3a827366" />


***

# Shares

*** 

* Navigate to the Shares tab on your server manager and right click to create a new share. 
> - Use SMB quick share option
> - Choose Fs01 Server 
> - Leave select by volume alone
> - Name it sales 

* Now we have local and remote paths to access this share 

<img width="266" height="107" alt="image" src="https://github.com/user-attachments/assets/d0032c5d-e88c-44a1-bb57-38666d11d827" />

### Make sure that at the permissions step to go into Custom permissions 

- That way you will be able to have the proper share settings 
- Remove access for everyone 
- Add full access for Sales-Users, and Domain Admins 

<img width="696" height="450" alt="image" src="https://github.com/user-attachments/assets/494ec7b6-49a0-4d82-8cf4-db72f4ec601e" />

***

- In order to test if you have access to the share in file share navigate to 
> - \\fs01-elijah 
- as one of the users or accounts with access

***

## Mapping a Network drive via Group Policy 

***

- Open Group policy management 
- Expand your forest until you get to your Domain then right click on it and 
> - Create a GPO in this domain under the SYS-255 OU, link it here
> - Name the GPO then click ok 
> - After this find your newly made GPO and right click to edit it
  > - Now expand the Preferences > windows settings > select drive mapping
  > - Now right click the blank setting select New > Mapped Drive 
  > - From the dropdown choose create, Check the Reconnect box, Label the drive, And select a drive letter (I did A)
  > - In the Hide/Show this drive select "show this drive" Leave Hide/Show all drives as "no Change" 
  

- In the new drive Properties window we are still in 

<img width="719" height="437" alt="image" src="https://github.com/user-attachments/assets/41a44c7d-afc2-443e-85a7-115435c00923" />

- Click on the common tab at the top 
> - then check the box "Item -level targeting 
> - then click the targeting box 
> - a new window will pop up called Targeting editor
> - Click new Item it is a dropdown menu 
> - Select Security Group 
> - In the groups section designate the path Sales-Users
> - Once that is done Click ok to close both windows 

### The group policy has to be under the folder or group in which is it affecting I think


***

### Resources 

https://woshub.com/map-network-drives-shared-folders-gpo/ 

https://activedirectorypro.com/map-network-drives-with-group-policy/





