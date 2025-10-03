
DO REVERSE DNS FIRST 


The first thing I did for this lab was make sure I had the proper network devices selected as well as the proper network type. 

<img width="831" height="250" alt="image" src="https://github.com/user-attachments/assets/ec74593e-7e0e-4397-bd4d-bd3342e1e970" />

I made sure that my AD is on my LAN side of the firewall. 

*** 
Then I set up two spare accounts on my AD 

<img width="868" height="661" alt="image" src="https://github.com/user-attachments/assets/d60edb77-a80f-4687-bb0c-48490ca6159f" />

Now I am setting up the internet and the IP With the following IP and default gateway, and DNS 

<img width="833" height="646" alt="image" src="https://github.com/user-attachments/assets/ee5efa4c-3993-4dd4-b3db-7df85eddc3fd" />
 
After setting up my IP making sure my time is correct changing my hostname I now have the following information upon restart

<img width="647" height="286" alt="image" src="https://github.com/user-attachments/assets/7528ff10-cb4b-43d6-bfcf-d1e2bba6955a" />

Now we are gonna add roles and features 

<img width="320" height="161" alt="image" src="https://github.com/user-attachments/assets/bbefcf4a-b577-4935-8e95-807f79a50b07" />

***

We are gonna create a new forest 

<img width="654" height="485" alt="image" src="https://github.com/user-attachments/assets/13ce13a9-d14b-4e6a-9a50-d11a5f5e85b7" />

We are now gonna create root domain name being elijah.local 
this will give us an error but we are going to fix it later 

<img width="683" height="493" alt="image" src="https://github.com/user-attachments/assets/1960dfd1-4f8f-4f23-9180-0283bfff9da8" />

Then after that install the active directory and domain service 

<img width="768" height="525" alt="image" src="https://github.com/user-attachments/assets/e2c15623-c724-41cb-9af7-a54df72a2480" />

once this is complete log into your new admin domain account and open the dns manager this can be done by right clicking on the domain and selecting "DNS manager"

<img width="813" height="601" alt="{9663AFCD-15A0-47B1-A407-B084F2DA631A}" src="https://github.com/user-attachments/assets/2cbc9076-4e31-4e8b-b102-54ef95608f76" />

From here we are gonna do a reverse look up since our server is pointing to 127.0.0.1

<img width="257" height="410" alt="{0A530266-9E04-415A-AFC3-A8D990618172}" src="https://github.com/user-attachments/assets/75ef7120-0d4b-4389-bb45-8bb2d9533732" />

Select new zone and follow the prompts until you get to this screen 

<img width="629" height="490" alt="{4B1450E0-8D87-4801-B0E2-25E3FDCAD723}" src="https://github.com/user-attachments/assets/b11b6182-d5bb-4dda-addb-2d00c8eed535" />

put in the ip 10.0.5 

then compete the process after this we need to add a forward lookup 

<img width="308" height="487" alt="{2C3A2258-9B21-4EC5-910A-0820CFBA8A20}" src="https://github.com/user-attachments/assets/d971bb23-49b7-4547-9261-023cbb1c42d8" />

select new host (A and AAA) then follow along and input the proper information 

<img width="503" height="449" alt="{1D001ECE-80B9-4AA4-89BC-4953EFCCA86A}" src="https://github.com/user-attachments/assets/1c3fb545-0d18-4691-8bd4-8f843882ab83" />

Once that is finished go to your reverse look up folder and add a new pointer 

<img width="643" height="458" alt="{E94C94C7-A5F7-4564-9371-E6CDE7E5835A}" src="https://github.com/user-attachments/assets/809dfdf2-396e-47d0-aeae-bd7964d690be" />

With the address 10.0.5.5 and the same naming scheme as you did with the others 

Then once you are done you should have something that looks like this 

<img width="647" height="443" alt="{DF0A8E2B-9755-4C2E-BA89-0FCBDB4D093C}" src="https://github.com/user-attachments/assets/0cccbc94-7e36-4cf6-bf7c-c444752d1d9c" />

once this is done we are going to add some users 

<img width="841" height="547" alt="{4CC2AAD3-E714-4AD8-B54C-65869E8B8A0D}" src="https://github.com/user-attachments/assets/9488f00e-3baa-4e51-9c31-4ee7140c181b" />
 
Now we need to add a named domain admin account and a named non-privileged domain user account

<img width="318" height="36" alt="{DC875A18-2557-4866-A251-AA8F238ABA4D}" src="https://github.com/user-attachments/assets/dd3c7970-81c6-467c-8423-e81d68a3785e" />

Once this is done one account you should have added to the domain admins group and the other should just be a basic domain user 

Now we have to prep our workstation to join our domain first change the dns to be our ad01

<img width="420" height="517" alt="{6CA0942E-44E3-4038-AAFA-70D48D185E3C}" src="https://github.com/user-attachments/assets/e33821fa-bb5f-4ec8-9072-15963fb16438" />

From here join them to the domain using your domain admin account 

<img width="512" height="477" alt="{70279FC2-064D-4117-B68F-C0CAA84F608E}" src="https://github.com/user-attachments/assets/6cbbd7e7-fde8-4278-8bea-6bd41a46dc91" />

After this I had to restart my computer then I logged into my basic domain user account 

<img width="315" height="394" alt="{9CCECB60-C988-4630-9B8E-E09F92B63C4B}" src="https://github.com/user-attachments/assets/6d7bd5f8-eed4-4eda-90f0-92e66459ba23" />

I also went and did a few nslookup commands as well as whoami and hostname for deliverables as well as to make sure everything was configured properly.

congratulations for joining your workstation to your domain 

<img width="626" height="444" alt="{9055A06C-2B6E-4699-B965-3B3C89643CB0}" src="https://github.com/user-attachments/assets/c02b4238-a1c5-4b7a-a821-64f6e1f2c994" />

