# Milestone 2
### Summary 
This milestone had us install Windows Server 2019 and configure (plus install) AD and DNS to that server. Additionally, VCenter was installed, with licenses being assigned to both VSphere and VCenter. Domains (firstname.local) were also created, and VCenter was also given SSO Integration using our domains. The Windows 2019 also got sysprepped, and we took base snapshots to make sure they can be cloned later for any newly created system. I will later describe any difficulties in the reflection portion at the end. 

### Uploading the ISOs using SSH and wget
This portion requires us to go to the super(X).cyber.local, log in (as usual) on mgmt1. We need to enable SSH to continue, which can be done by going to **Host ==> Actions ==> Services ==> Enable Secure Shell (SSH)** (as shown below).


Once this is done, use your mgmt1 box to SSH into ESXi, and navigate to your datastores by running the following commands:
``ssh root@super7.cyber.local`` + ``cd /vmfs/volumes/datastore2-super7``

From there, you will be able to get the iso files needed, and once you download them, they will be available through datastore2 on ESXi. (The commands will be shown in action below):

AD can be set up after we have all the files we need. 
### Creating AD and starting Sysprep
This VM will use the following settings: 
![](https://github.com/DLyman2022/SYS350/blob/040e1d263bc77c6c84f607a658479f5b0846b3fa/Screenshots/Milestone2/ad350.PNG)

The only glaring changes here are: 1) Network Adapter 1 should be set to VM Network (for now) and 2) CD/DVD Drive should be changed to datastore ISO (for now) to get AD350, but additionally 3) Make sure disk provision is thin, not thick provision. Otherwise, the following settings should be applied during the initial setup 
1) Name the box ad350-firstname (you will eventually change the computer hostname to ad350, but the time is not there yet)
2) Use ESXi 7 + Guest OS Family (Windows) + Microsoft Windows Server 2019 (64-bit) 
3) When given the option, put it on datastore2. 

Eventually, sometime after creation, you will begin setting things up-- but make sure you select **Server 2019 (Desktop Experience) for the GUI. You can, by all means, run it on the Server Core but you will be making it unintentionally hard for yourself.

As soon as you are able to (you may need to network the box because when my box was not networked, it was giving trouble installing and checking for updates), make sure the updates have _all_ been applied. The box may have to be rebooted a couple of times for all updates to have been applied. You should be able to set the updates to manual normally through Server Manager or by running sconfig (if your system supports that). 

Make sure you set the system time (as you would on your own computer) to your current time zone (typically (UTC-05:00) Eastern Time (US & Canada)). Installing VMWare tools (through the ESXi GUI) is also somewhat easy-- all that needs to happen is to right-click ``ad350-firstname`` ==> ``Guest OS`` ==> ``Install VMWare tools``    