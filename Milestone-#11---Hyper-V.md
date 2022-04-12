# Milestone 11 (Hyper V)
## Summary/Reflection

### Installing HyperV + Management Tools
This portion of the lab was somewhat time-consuming because I haven't done this that often. The gist of what is happening here is that our ESXi installs will be overwritten by Windows Datacenter. For some of us, there was a need to plug in USBs with UEFI installs of Windows Datacenter/Server 2019-- for others, this step didn't need to be taken. We then follow this up with powering off our Super server and then powering it back on. When the server boots up, as I had to use the virtual console, use the virtual keyboard, and continue hitting F11 until you see something similar below: (Go for the UEFI: KingstonDataTraveler 3.0 in this case!)

![image](https://user-images.githubusercontent.com/54783242/162870428-53176db0-f65c-432d-b8a3-4e4344c355fd.png)

From this point, you will want to make sure that you select Windows Datacenter/Server 2019, deleting any partitions on the smaller drive (essentially having to get rid of all partitions in my case). Eventually, Windows will be installed and you will be able to set up your Administrator account, and you should be able to log in (assuming you don't set up the wrong password). Make sure you (for good measure), rename the system to your super# (if your # is 7, for example, rename to **super7**). 

### Configure HyperV Network
One of the first few things we want to make sure we do is enable Remote Desktop on the server (going to `Server Manager` > `Local Server`, there is an option to enable it there)

### Installing WAC

### Creating/Configuring pfsense

### Creating/Configuring Windows 11 Host 

