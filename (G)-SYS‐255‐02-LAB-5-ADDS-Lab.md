# In this Lab I worked a lot with group policy users and computers 

First thing we did on active directory was set up a SYS-255 OU with the following OU in it 
- computers 
- users 
- groups 

*** 
To these OU's we moved wks01 as well as created 3 new users 
- alice 
- bob
- charlie 
***
We also made a group called Custom desktop, which alice and bob are apart of. Once this was done I got to move on to making some group policies.
***
Group Policy can be found on your AD under server managers in tools. 

Once I was there under the SYS-255 folder I made a new GPO called sys255-desktop, then click on sys255-desktop 

First thing we need to do is add our group to the scope of this group policy 
add custom-desktop to the groups affected and remove authenticated users.


