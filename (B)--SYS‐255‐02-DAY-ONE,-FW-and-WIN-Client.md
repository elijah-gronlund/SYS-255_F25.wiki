
<img width="871" height="711" alt="image" src="https://github.com/user-attachments/assets/db2b3169-735a-4508-8d6b-e80f79e03892" />

# LAB 1 

LAN Local Area network 
WAN None local network public network no filter 

WAN 10.0.17.0/24 - Firewall - Router - Gateway - LAN 10.0.5.0/24 

.17 is unique it is assigned to us personally 

Everybody has a LAN I am responsible for my LAN 

On our LAN there will be more and more devices as we go along, I will have to change Ips as we go 

I have to make workstation connected and working rom my account through/ in and out of my firewall. 

I am meant to create a Firewall and configure two subnets 10.0.17.0/24 WAN and 10.0.5.0/24 LAN 

Set up your WKS first on Proxmox and change it to you're name and make sure its on LAN

Before launching My Fire wall I need to go to Hardware and assign net0 to WAN!

<img width="847" height="217" alt="{6C6B547D-E9DD-4B9F-934A-90A770CDE385}" src="https://github.com/user-attachments/assets/8640d093-3d73-4673-8e84-0b932f00f2a3" />

and I need to assign net1 to LAN I also took note of there Mac addresses 

<img width="870" height="256" alt="{726DD129-0B6D-48C7-BD1C-AEB0AC4B50B0}" src="https://github.com/user-attachments/assets/3414c9e7-4210-4f0e-91d0-412e28761761" />

After they both have been assigned I took note of each of there MAC addresses so I could easily identify them down the road net0 IP BC:24:11:DA:39:83

Same thing here the MAC address for my other network adapter for later net1 IP BC:24:11:8F:86:21

Once this is done I can use the Option 1 to reassign My network interfaces, making sure to double check the MAC addresses since my NET0 and NET1 are flipped

Here I can see both of the MAC addresses 

<img width="564" height="126" alt="image" src="https://github.com/user-attachments/assets/32ff0714-895f-4bbc-80c4-692d356a11ee" />

Currently My NET0 is set to LAN 

And my NET1 is set to WAN 

DO NOT SET UP VLANS YET

Since again mine are flipped I have to make sure I doing the correct wiring from WAN to WAN and LAN to LAN 

<img width="991" height="531" alt="image" src="https://github.com/user-attachments/assets/48ed5f32-a7e8-4edb-9d59-c66b38f8d993" />

Once you have properly configured your WAN and LAN you may Proceed 

<img width="380" height="90" alt="image" src="https://github.com/user-attachments/assets/4324f350-1bda-490b-bc31-394823d718d0" />


Once that is complete and we have successfully assigned out proper network interfaces it should bring us right back to the options page.
 
<img width="932" height="316" alt="image" src="https://github.com/user-attachments/assets/5c0609d2-4a9c-4169-8a9a-68243376c88e" />

From here we now need to set up our IP's to ensure that our networks can communicate. 

You can do this by selecting option two "Set interfaces IP addresses" 

<img width="1112" height="673" alt="image" src="https://github.com/user-attachments/assets/67d80e39-dc9d-4903-b109-56bf67fa1edf" />

Then proceed to select your WAN interface and set its IP to the one that Joe Eastman has assigned you in the Networking Ip spreadsheet. Make sure that you DO NOT CONFIGURE WITH DHCP. My IP I was assigned was 10.0.17.103

After this I need to set my Subnet mask. For this firewall that will be a 24 bit subnet mask. 

<img width="602" height="131" alt="image" src="https://github.com/user-attachments/assets/c2957594-8495-4c12-aa39-b3f045fd5d82" />

<img width="904" height="169" alt="image" src="https://github.com/user-attachments/assets/45c74f68-1a37-4496-899e-17d539a75794" />

Then we have to designate an upstream gateway address. 
We will be using 10.0.17.2

<img width="1104" height="651" alt="image" src="https://github.com/user-attachments/assets/e48cc102-d5b7-4a15-bede-e55e28d3dbd9" />

Make sure that you set this as your default gateway, after that is done, if prompted about IPv6 and DHCP6 say no.
Then press enter when asked to input an IPv6 address to skip it
make sure the DHCP server is not enabled 
and do not revert to HTTP for web configuration protocol we want to use secure https

Once that is all done press enter and you will be set back at the main menu. 

Now that we are back at the Main menu we need to Configure our LAN network 

<img width="871" height="121" alt="image" src="https://github.com/user-attachments/assets/7bdea232-1844-420e-938d-80acbd19c08e" />
(ALSO I HAD TO SWITCH THE NAMES TO MAKE THIS SMOOTHER) 
(I ALSO SWITCHED THE MODEL OF BOTH NETWORK DRIVERS) 

<img width="769" height="222" alt="image" src="https://github.com/user-attachments/assets/3e760ae1-8dc4-4cf9-a9d7-c2784da669a5" />

<img width="734" height="195" alt="image" src="https://github.com/user-attachments/assets/ffee1fe1-1daf-4236-a65a-040c0ab22b8f" />

(This was all done due to an issue with not being able to connect to my 10.0.5.2 IP address from my work station, however at the end of the day I found out that I simply didn't set up my LAN so we are doing that now.)

Before you launch the workstation make sure that you set the network adapter to LAN 

<img width="871" height="480" alt="image" src="https://github.com/user-attachments/assets/1fa40139-b69f-40d1-9901-bb2598ed2933" />

Do not configure with DHCP and use the network IP of 10.0.5.2 and a subnet mask of 24, From here do not use upstream gateway just press enter and refuse DHCP and HTTP. 

<img width="954" height="156" alt="image" src="https://github.com/user-attachments/assets/76cff86a-0176-4196-974d-48956306cbcb" />

We will be coming back to this later once our Wks is all set up 

One you have launched the workstation, on the windows search bar in the bottom left type 

lusrmgr.msc 

this will take you to where you can create new users and groups 

from hear right click to create a new user, after that select that user and make them an administrator. 

<img width="682" height="607" alt="image" src="https://github.com/user-attachments/assets/931654e0-6a33-4f60-a644-e3c4ea017f02" />

After this you have just created a local administrator

Now you need to modify the network settings select "open network & internet settings" 

<img width="302" height="131" alt="image" src="https://github.com/user-attachments/assets/f0748c4d-1ebf-482d-98b3-dee4695bbc67" />
 
Then select "Change adapter options" 

<img width="448" height="258" alt="image" src="https://github.com/user-attachments/assets/459834e7-4cee-4ded-a1cc-e99836c53c05" />

Then after that select "Ethernet"

<img width="675" height="570" alt="image" src="https://github.com/user-attachments/assets/38a33d3f-15f2-4010-931d-841cb52db4e2" />

Then click on "Properties"

<img width="398" height="470" alt="image" src="https://github.com/user-attachments/assets/7ff3c389-d73b-4d49-a448-c1f5095dba37" />

From here select IPv4

From here on out you need to make sure to set up the proper IP Subnet mask as well as the default gateway and DNS 

<img width="379" height="443" alt="image" src="https://github.com/user-attachments/assets/106b4974-eae4-45e8-bd23-f267e7d4d064" />

Now you should be able to go to your WKS and access the 10.0.5.2 IP 

<img width="683" height="478" alt="image" src="https://github.com/user-attachments/assets/d7ba3e37-e1bf-4e7c-97c9-72340e8386df" />

From here use the password for pfsense from default passwords then breeze throw the wizard setup 

<img width="510" height="215" alt="image" src="https://github.com/user-attachments/assets/ebaa58ea-95e2-4593-bf22-d99b42a1ed6f" />

<img width="488" height="112" alt="image" src="https://github.com/user-attachments/assets/e65b7be0-2325-49dd-93ff-e0f1f828d7c3" />
<img width="199" height="43" alt="image" src="https://github.com/user-attachments/assets/0539d527-0ff5-4d93-be65-6dd515380bef" />
<img width="398" height="92" alt="image" src="https://github.com/user-attachments/assets/37de0f60-a374-49e7-a7f7-f5061561a2e0" />

LEAVE THE OVERIDE BOX CHECKED 

<img width="558" height="108" alt="image" src="https://github.com/user-attachments/assets/eb590ae8-1a57-4282-a84f-3f1853746c12" />

For this simply uncheck the box RFC1918

<img width="518" height="121" alt="image" src="https://github.com/user-attachments/assets/d4bd628d-1dd5-40fb-b92d-a59c9e84b00b" />

Now to ensure that this works to do so we are going to go to our firewall and ping champlain 1 
<img width="914" height="152" alt="image" src="https://github.com/user-attachments/assets/3f075870-8335-4724-860d-dbdbcc4eaa76" />

to get out of this simply type exit to return to the main menu

after this go to your workstation launch powershell and use the commands whoami, hostname, ping -n 1 google.com and ipconfig /all 

then navigate to cmd on the wks01 and run tracert -h 3 champlain.edu 

this shows you what hops are made to get out of your bunker to get there 
<img width="422" height="126" alt="image" src="https://github.com/user-attachments/assets/fe810d6a-154a-4b5d-b40a-aefd21f892bf" />

From LAN to WAN to the cyber.local network 