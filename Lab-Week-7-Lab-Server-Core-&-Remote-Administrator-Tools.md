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
> - Right click on the domain go to New > Groups
> - Name it `Sales-Users`




