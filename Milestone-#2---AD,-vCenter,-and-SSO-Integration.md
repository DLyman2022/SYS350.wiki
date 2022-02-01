# Milestone 2
### Summary 
This milestone had us install Windows Server 2019 and configure (plus install) AD and DNS to that server. Additionally, VCenter was installed, with licenses being assigned to both VSphere and VCenter. Domains (firstname.local) were also created, and VCenter was also given SSO Integration using our domains. The Windows 2019 also got sysprepped, and we took base snapshots to make sure they can be cloned later for any newly created system. I will later describe any difficulties in the reflection portion at the end. 

### Uploading the ISOs using SSH and wget
This portion requires us to go to the super(X).cyber.local, log in (as usual) on mgmt1. We need to enable SSH to continue, which can be done by going to **Host ==> Actions ==> Services ==> Enable Secure Shell (SSH)** (as shown below): 

![](https://github.com/DLyman2022/SYS350/blob/59029cb0493bf1e5c61bfb9a6a1a641cd53c1d67/Screenshots/Milestone2/ssh.PNG)


Once this is done, use your mgmt1 box to SSH into ESXi, and navigate to your datastores by running the following commands:
``ssh root@super7.cyber.local`` + ``cd /vmfs/volumes/datastore2-super7``

From there, you will be able to get the iso files needed, and once you download them, they will be available through datastore2 on ESXi. (The commands will be shown in action below):

![](https://github.com/DLyman2022/SYS350/blob/59029cb0493bf1e5c61bfb9a6a1a641cd53c1d67/Screenshots/Milestone2/wget.PNG)

AD can be set up after we have all the files we need. 
### Creating AD and starting Sysprep
This VM will use the following settings: 
![](https://github.com/DLyman2022/SYS350/blob/040e1d263bc77c6c84f607a658479f5b0846b3fa/Screenshots/Milestone2/ad350.PNG)

The only glaring changes here are: 1) Network Adapter 1 should be set to VM Network (for now) and 2) CD/DVD Drive should be changed to datastore ISO (for now) to get AD350, but additionally 3) Make sure disk provision is thin, not thick provision. Otherwise, the following settings should be applied during the initial setup 
1) Name the box ad350-firstname (you will eventually change the computer hostname to ad350, but the time is not there yet)
2) Use ESXi 7 + Guest OS Family (Windows) + Microsoft Windows Server 2019 (64-bit) 
3) When given the option, put it on datastore2. 

Eventually, sometime after creation, you will begin setting things up-- but make sure you select **Server 2019 (Desktop Experience)** for the GUI. You can, by all means, run it on the Server Core but you will be making it unintentionally hard for yourself.

As soon as you are able to (you may need to network the box because when my box was not networked, it was giving trouble installing and checking for updates), make sure the updates have _all_ been applied. 

Also, make sure that you create a user named (firstname)-adm that is a member of Domain Admins and well as the Enterprise Admins group.

The box may have to be rebooted a couple of times for all updates to have been applied. You should be able to set the updates to manual normally through Server Manager or by running sconfig (if your system supports that). 

Make sure you set the system time (as you would on your own computer) to your current time zone (typically (UTC-05:00) Eastern Time (US & Canada)). Installing VMWare tools (through the ESXi GUI) is also somewhat easy-- all that needs to happen is to right-click ``ad350-firstname`` ==> ``Guest OS`` ==> ``Install VMWare tools`` 

This will put into motion the remainder of this second portion which involves networking, sysprep, working with making ADDS/DNS work, and creating a domain + DNS records.

1) Run sysprep through the following [script](https://raw.githubusercontent.com/gmcyber/480share/master/ssh-prep.ps1) If it fails, reboot the system and run the last line of that script before powering off (assuming it works) creating a "Base" image. Now, you can change it to ad350-'firstname'
2) Networking files and addresses: 
  - Has DNS records that need to be added _with_ associated pointers (PTR records). This has you dealing with ad350-firstname, mgmt1, center, super(X), and your pfSense box in one go.
  - Make sure you set the IP To 10.0.17.4/24, with a gateway and DNS of 10.0.17.2, and a search domain of firstname.local. Adding the system to the domain is pretty simple once you have every other followed step.

There is also a chance that, within reason that your work is somewhat similar: 
[this entry](https://github.com/DLyman2022/Tech-Journal/wiki/SYS255-F19-Week-2)

### VCenter
Once everything from there is done, it becomes very important that IPs have been changed so that things can run correctly. The only problem here is that normally we would run commands like: ``sudo mount /dev/cdrom /mnt`` and change to the installer's directory and then run ``./installer`` afterward. I wasn't able to do this and I had to install it manually (finding it, getting the right installer, and installing it that way). 

Assuming things go right, however, you will find: ![](https://github.com/DLyman2022/SYS350/blob/59029cb0493bf1e5c61bfb9a6a1a641cd53c1d67/Screenshots/Milestone2/vce.PNG)

By going through each step in the installer:
1) Deployment Details 
* Target ESXi host: super7.damion.local
* VM name: vcenter
* Deployment size + storage size: Small + Default 
2) Datastore details 
* (datastore2-super7, thin provision)
3) Network details
* Network: 350-internal
* IP settings: IPv4, static
* IP address: 10.0.17.3
* Hostname: vcenter.damion.local
* Subnet mask or prefix length: 255.255.255.0 (or /24)
* Default Gateway + DNS Servers: 10.0.17.2/10.0.17.4
* HTTP Port/HTTPS Port: 80/443

The second stage is somewhat similar:
1) Network details are same as above.
2) vCenter Server Details:
* Time synchronization mode: Synchronize time with NTP servers
* NTP Server: pool.ntp.org
* SSH access: disabled
3) SSO Details:
* Domain name: vsphere.local
* User name: administrator 
* if any option to remain opted out of CEIP, do so.
### VCenter Updates
In this case, make sure you go to a different instance of vcenter: https://vcenter.(yourname).local:5480

From there, you should be given the option (after you log in, on the left-hand side) to click on **updates** to update our system to the most recent version of vCenter/vSphere. You should also be given similar options to right-click onto vcenter.yourname.local to create a new datacenter called SYS350. 

You will be able to add a new host that uses: 
* Name: super7.damion.local
* Location: SYS350
* Version: VMware ESXi 7.0.0 build-15843807
* License: (Evaluation License by default)
* Networks: (VM Network, 350-internal 
* Datastores: (datastore1/datastore2-super7)
* VM Locatio: SYS350

By going into Vsphere and clicking on "Licenses" (Should be under Administration ==> Licensing ==> Licenses), you should be able to add licenses for vCenter and vSphere (both should be found in SYS350 Creds email). Make sure you assign it using the assets tab 

### SSO Integration (involving Active Directory)
* Make sure that AD has its time synced with pool.ntp.org. If it is, disregard and run ``w32tm /query /source``. If it's not, run the following command in powershell: ``w32tm.exe /config /manualpeerlist: pool.ntp.org /syncfromflags:manual /update`` before updating it with ``w32tm /config /update``.
* Back on vSphere's administration tab, look for SSO at the very bottom and choose the ``Configuration`` option:
  - Click identity provider and add identity source as AD, making sure it is added to the directory that way. Make sure you set it as the default identity source (or trying to log in via (yourname)-adm will not happen)
* Go back to Users + Groups, going to groups ==> Administrators ==> Add user from damion.local ==> Add Domain admins to it 
* If successful, you would see something along the lines of (as an example) ``jimbo-adm@jimbo.local`` where administrator@(et cetera) was before.  

### Reflection 
There were a couple of issues, some of which got remedied ASAP-- alas some others that weren't quite as nice. The first one was setting the NTP pool for syncing the time-- it took about 20-30 minutes to get it to work because the ways it was supposed to work didn't work, namely a regedit strategy that didn't end up working (but the command I used did!). The second issue is that I forgot to set the identity source to default, which slowed down the end of the assignment _however_ that problem was easy to fix once I backtracked. Otherwise, I think things went quite well, and everything turned out quite alright despite some bumps in the middle and towards the end. 