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



 


 

