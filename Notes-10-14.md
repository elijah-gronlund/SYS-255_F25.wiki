# Class Notes 
*** 

- Apache is a large umbrella project 

- WEB protocol has no management of a session it works on the fact that the session is already made and maintained 

***
### REALMD

> - It allows us to leverage a centralized authentication of AD for our Linux System 
> - each Linux system has its own local /etc/passwd and /etc/shadow 
> - REALMD allows us to join Linux servers to Windows AD Domains 
> - You can have a single point of administration over all accounts for the entire AD 

**Samba is the universal translation for Linux** 
**SMB is the universal translation for Windows**

**Linux calls Domains Realms because of REALMID and LDAP** 
> - Our PowerShell codes asking for who was in our groups was interrogating LDAP  

LDAP stands for Lightweight directory access protocol
> - LDAP SMB AND SAMBA do not TRANSLATE THEY SHARE A LANGUAGE 
 