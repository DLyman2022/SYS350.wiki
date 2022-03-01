# Milestone 6
## Summary + Reflection
This lab required us to create/add a new NFS datastore to our Virtual environment (VCenter). We also played a bit with Active Directory by creating groups and users, changing permissions to allow certain users certain abilities, which considered both AD and VCenter-- as both were necessary for the completion of this assignment. This also included editing of roles after they had been cloned-- it was my first time doing it overall, but it wasn't too bad. 

As far as a reflection goes, I will address Part 8/Deliverable 8 of this assignment, because NFSv3 isn't necessarily the most secure since it lacks the ability to use Kerberos 5 for authentication purposes. Technically it _can_, but the hope is that later versions (such as NFSv4) rectify that issue. The only way to really manage the issue is the limit the connections (through the network), and therefore only use it on networks where it is not going to be externally connected to. 

As far as the rest of the reflection goes, however, I only ran into a few issues (some of which were seemingly self-inflicted...). Those issues were, of course, very limited... the first issue came towards the beginning with the SMB shared folder (reference **Connection to our SMB shared folder** to see the full remedy), which required 3 sets of commands to make it work. The second came at my own expense, where my entire instance of vCenter went down, making me unable to progress further into the lab until I did a full restart of VCenter (from ESXi). It wasn't too bad after that, but that halted any necessary progress for about 20 to 30 minutes.   

## Connection to our SMB shared folder
This portion, albeit short, gave me a bit of trouble (didn't want to work with me... only against me)... but I was able to get around it using these commands: 
```
sudo apt-get install cifs-utils
mkdir super7
sudo mount -t cifs -o user=super7,vers=1.0 //192.168.3.10/super7 super7
```

You should be prompted for a password-- you will enter the same password as you would with cncs-sysadmin (check SYS350 creds email if you have access to it)

***

## Adding the NFS Share on VCenter
Using VCenter (and your admin account), you will want to go to datastores, right-click it, and select Storage, and within Storage, ```New Datastore```.

From there, you should be prompted with options... from those options choose: 
1) NFS ==> NFS 3
2) Name ==> synology-super7 (or whatever number your system uses) 
3) Folder ==> /volume1/super7 (or whatever number your system uses)
4) Server ==> 192.168.3.10 ==> Host(s) ==> super7.damion.local 
5) Check the summary and finish (see summary below):

![image](https://user-images.githubusercontent.com/54783242/156080259-49586d33-3642-4fde-bbc8-be4a2a6b3a04.png)

Once completed, you should be able to see this new datastore and any test files/folders you created from earlier when you mounted the drive (see below):

![image](https://user-images.githubusercontent.com/54783242/156081060-59e7f00c-7616-4346-ad7c-2f3600c4fed3.png)

***

## Deploy a template to NFS Datastore
Like we have pulled off before for deploying an OVF template, follow the steps below: 
1) Click on sys350 (right-click) ==> Deploy OVF template 
2) Select the URL you wish to use (http://192.168.3.110/ova/xubuntu.21.10.2022.base.ova in the case of this one)
3) If not already named this, name it "xubuntu.21.10.2022.base"
4) Set compute resource to super7.cyber.local (although we might have super7.damion.local in this case), review the details, hit next...
5) Select synology-super7 for the storage, setting it to a thin provision, while making sure the destination network has been set to 350-internal. 


This will take some time after step 5... you should take a break and start working on the next portion (Setting up roles) while it finishes. 

***

## Setting the roles for users (plus adding a couple of groups)
For this portion, we will right-click sys350 (again) while in VMs and Templates. From here, select New Folder ==> New VM and Templates Folder. We will create three folders (initially), named Nested ESXi, Production, and rbac in the root folder of sys350. In the rbac folder, we will create four more folders for alice, bob, charlie, and shared-vms.

Going to the ad350 box (AD), using Active Director Users and Computers section of your AD DS section, we will create two groups and three users. The users will be named alice, bob, and charlie, while the groups will be named sys350-power-user AND sys350-restricted-user. User alice will be placed in the power user group, while bob and charlie will be put in the restricted user group. Logging in initially on vCenter will be futile attempts-- our named -adm user can rectify that. 

Right-clicking the VM folder you want to have group access is simple enough, as you specify the domain (yourname.local), the group (power for alice, restricted for bob and charlie), and the role (Virtual Machine power user for alice, console user for bob and charlie). Also make sure you check the "Propogate to children" option to make it easier for the users. Changing the permissions for any given user (alice in our case) is as show below: 

![image](https://user-images.githubusercontent.com/54783242/156083221-3fec8ea8-3516-4f43-a77d-5d26e37b7c14.png)

Moving any VM (such as one of the *-clone1 boxes) into the alice folder is simple enough-- only alice should see it when they log in. (As shown below):

![image](https://user-images.githubusercontent.com/54783242/156083446-17637528-e476-4bf9-8b7e-7e946e5d322a.png)

In our case here, we will change the permissions of our shared-vms folder, where the "power users" get the power user access, and the "restricted users"get console user access. alice gets more actions than both bob and charlie given the two different groups. Permissions will look more like: 

![image](https://user-images.githubusercontent.com/54783242/156085270-d67174a5-a52f-4b32-adc4-1f5e96934c26.png)

***

## Edit a VCenter Role 
The final portion here involves editing VCenter roles. As admin (yourname-adm) on vCenter, you will need to follow these steps:
1) Navigate to administration, looking at the top left with the three lines-- administration will be in that pane.
2) Navigate to access control ==> Roles
3) Find + Select Virtual Machine console user (clone it and then name it Virtual MAchine Console User No Power" or something somewhat similar. 
4) Once created, select the cloned role and edit it so that everything looks similar to the screenshot below: 

![image](https://user-images.githubusercontent.com/54783242/156086152-1751c250-0c16-4b07-9f0b-927fa4c43379.png)

Once that has been saved, return back to VMs and Templates, go to the shared-vms folder, and check the permissions tab. Selecting DAMION\sys350-restricted-user, you will edit the role and change it specifically to the one we created (no power), and click propagate to children, and select 'ok'. After this, we will log out of the admin account, and move on to the restricted user named "charlie". We will log in as charlie, and we should only be able to see the following (without the option to power on or off the VMs) as shown below: 

![image](https://user-images.githubusercontent.com/54783242/156086416-ef36c4c6-9a16-4de6-9a43-9df0e86a2d02.png)





***

