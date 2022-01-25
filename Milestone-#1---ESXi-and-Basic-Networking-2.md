### Prerequisites before starting
* You have the login credentials for super-ipmi (check the email labelled "SYS350 Creds")
* Since we are likely dealing with viewportal, you are able to access it through basic means such as **https://super-ipmi(your-number).cyber.local** (If your number was 1, it would be super-ipmi1.cyber.local, and so on).

## Dealing with Console Redirection
* Using that super-ipmi website with your specified number, you will look at the creds provided in the SYS350 Creds email (namely, **cncs-sysadmin** and the associated password) to login to the Supermicro (super-ipmi) server.
* From there, go to ``Remote Control`` ==> ``Console Redirection`` ==> ``Launch Console`` 
* When in the console, you will click ``Virtual Media`` ==> ``Virtual Storage`` and use Device1. You won't be able to do anything until you access **\\rackstation2.cyber.local\CYBER-SHARE\ISOS\S22**, from which you should make sure you pull down the .iso for VMware-VMvisor-Installer-7.0.0 to the desktop.
* Once you have pulled the file to the desktop, you should go back to Device1 and change the ``Logical Drive Type`` to ``ISO File``, while directing it to the image file/path you pulled to the Desktop-- once you've selected it, click ``Plug in`` to begin. 
* You will want to restart the box and use the Virtual Keyboard (clicking Virtual Media again and choosing the alternate option) to hit F11 to get to the boot menu so that you can pick the **UEFI Virtual CDROM** to boot to the installer.

### VMWare Installer 
* After selecting the boot for the installer, you should go through a semi-long process. No VMFS or claimed partitions should be used here. You should have 2 drives (Samsung SSD and Micron_1300), you are going to want to choose the smaller of the two (assuming there is a large difference between them... in my case Micron had a capacity of 476.94 GiB and was therefore the smaller of the two).
* After you choose the Micron_1300, pick the defaults but make sure you choose a strong root password when prompted-- you will hit F11 to install, and then go back to Virtual Media to go back to Virtual Storage and click ``Plug Out`` 
* Reboot the box and see the foster DHCP IP address, you will likely change this in accordance with the Network Assignments spreadsheet later on.

### Management Network Configuration
* Firstly, look at the Hypervisor/Network Assignments spreadsheet and use your assigned ESXi IP, Foster Gateway, and CYBER.LOCAL name server(s). You will access this by using the Virtual keyboard and using F2 on it, and you will use the **static** over the **dynamic** option to set the IPv4 address. 
* Afterwards, you will select the DNS Configuration Option to use your assigned Hypervisor name (in the spreadsheet), which we can denote as superX, where X is any number. If X was 1, it would be super1, if X was 2, it would be super2, and so on. Whatever your number is will become the hostname.
* Once completed, you can save the changes and restart the network. You can then travel to super(X).cyber.local to use the ESXi UI-- you will log in under the username **root** and the password you set previously. 

***
## Using ESXi User Interface 
* After you have completed the first portion of milestone 1, we will traverse to the next primary step in our long list. Firstly, you will want to make sure you can log in to https://super(X).cyber.local (super1 if your hypervisor number is 1, 2 if 2, and so on.) Once logged in, you should see a **Navigator** tab-- you can click it to expand it to make traversing it easier. You should see a Host, Virtual Machines, Storage, and Networking tab.
* After that, select the Storage tab. This should bring you to a new page where you will have ``Datastores``. From here, you can rename datastore1 to include **-super(X)**, while clicking the **New datastore** icon to create datastore2-super(X). 
* When creating a new datastore, make sure you name it appropriately (as mentioned above), and make sure it is VMFS6 if not already set that way. 

### Uploading an ISO
* By going back to the CYBER-SHARE (mentioned previously), which will be under **\\rackstation2.cyber.local\CYBER-SHARE\ISOS\S22**, you will want to add the pfSense-CE-2.5.2 and xubuntu-21.10 ISOs to datastore2. To do this, go to ``Datastore Browser`` and click Upload once you are in datastore2. * You can traverse to the CYBER-SHARE, and then add those two .iso files. In the meantime, in the datastore browser, you can also click **Create directory** and name it 'isos' to move the files into once they have been uploaded. 
* Once completed, we can move on to the third portion involving VSwitches, Portgroups, and Internal Networks.

***
## Dealing with the VSwitches/Portgroups/Internal Networks
### Creating new Internal Switch 
* Back at the ESXi UI, while going back to the navigator tab, click Networking. On this page, we are only looking to use the first two tabs: ``Port Groups`` and ``Virtual Switches``. We will work with Virtual Switches first. 
* In the Virtual Switches tab, you will add a new standard virtual switch. You want to name it 350-Internal-- nothing too special needs to be done here. The second step will require you to go to the Port Groups tab, and follow the same steps.
* You will click **Add port group**, also name it 350-Internal, and set the Virtual Switch option to 350-Internal (the Virtual Switch you created). Afterward, you have completed this portion! The next portion concerns the creation of two new VMs: pfSense and a management box (mgmt1). 
***

## Creating the pfSense VM/Configuring it
* Firstly, the navigator tab becomes our friend once again! Go to the Virtual Machines tab and click **Create/Register VM**. 
* From there, you are creating a new virtual machine with the following settings:
``` 
When selecting compatibility, choose ESXi 6.5, click "Other" for the Guest OS family
When selecting the version, choose FreeBSD (64-bit)
When selecting storage, put this on datastore2
Put at least 2 GiB (Gigabytes) of RAM (2000 MB)
Under Hard disk 1, maximize the options and select Thin Provision over Thick Provision  
Add a second network adapter, putting the first on VM Network and the second on 350-Internal.
CDROM should use the ISO file and point to the pfSense ISO.
```
* You will go through the pfSense installation process. After installation _but_ before you reboot, power the machine off, change the CD to "Host Device", and snapshot the machine, calling it "Base" in the process. This will act as a golden standard in case things go wrong with your machine(s).

### pfSense firewall configuration (Part 1)
* em0 should have a basic Foster DHCP address that was created much earlier. If your interfaces aren't assigned already, make sure WAN is em0 and LAN is em1.
* For WAN/em0, set a static IP (Using 192.168.3.X, where X is a number you choose) with a /24 Subnet. Set the gateway to 192.168.3.250 when prompted.
* For LAN/em1, set the static IP to 10.0.17.2 with a /24 Subnet-- but make sure you select no for DHCP at this point in time. 
* This is all we are to do to pfSense until we configure the mgmt1 system. This is because we can complete the configuration using the IP address of 10.0.17.2 on the mgmt system once we have networked it, but with no access to the GUI, we cannot move further. 

### Configuring Management (mgmt1)
* This goes over the installation process, and the configuration of the box (up to this point).
* First and foremost, we are going to go through similar steps like when our pfSense VM was booted up-- creating a new VM, choosing the xubuntu ISO, and naming it accordingly. 
* For instance, I did super(whatever-the-number-is)-pfSense for pfSense, for management it could be super(whatever-the-number-is)-mgmt1.
* The requirements for this box are a bit beefier than the firewall, with recommendations of:
```
Set the CPU count to 2 (Default is 1) 
30 GiB with Thin Disk Provision (Default is Thick Provision) 
5 GiB of RAM
Set it to VMNetwork when installing
Of the choices, select Minimal Installation
When making accounts, which I only did for champuser the first time around...
Make them generic accounts, nothing fancy.
```
* Afterward, power the boxes off, remove CD-ROM from the system, and then snapshot as Base. This will serve as a base in case things go awry. 
* As far as configuration goes, however, you will want to put the system on 350-Internal post-installation.
* Set the address to 10.0.17.100 with /24 subnet, gateway of 10.0.17.2, and a DNS of 1.1.1.1. After that, you should be able to finish up the pfSense configuration using a web browser.

### Finishing up pfSense configuration (part 2)
* To finish up the configuration of pfSense, using the mgmt1 VM, go to https://10.0.17.2 and login using the base pfSense credentials. 
* Once in, go through the Setup Wizard and make the following changes:
1) Hostname will change to pfX (where X is your super number, be it 1, 2, 3, 4, 5, 6, etc), so if X is 7, pf7 would be your hostname.
2) Domain: (yourname).local
3) Primary DNS Server: 1.1.1.1
4) Unchecking the box that restricts RFC1918 Private Networks (should be checked by default) 
5) Whatever your admin password is, make sure you write it down/copy it down somewhere. Make sure it's secure. 