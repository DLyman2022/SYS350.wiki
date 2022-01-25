# Milestone 1 - ESXi and Basic Networking
###  Summary

### Prerequisites before starting
* You have the login credentials for super-ipmi (check the email labelled "SYS350 Creds")
* Since we are likely dealing with viewportal, you are able to access it through basic means such as **https://super-ipmi(your-number).cyber.local** (If your number was 1, it would be super-ipmi1.cyber.local, and so on).

### Configuring ESXi on SuperMicro + Console Redirection
* This portion focuses on using our super-ipmi link first (https://super-ipmi(your-number-here).cyber.local), where we can start working on **Console Redirection**, before moving into where to grab our file and beginning configuration (bleeds into VMware Installer/Management Network Configuration section(s) as well). 
* By accessing that link and logging in with the cncs-sysadmin credentials, you will be put into the System tab. From that tab, you will go from ``Remote Control`` to ``Console Redirection``, which should look something like this: 
![](https://github.com/DLyman2022/SYS350/blob/e2fa3ceb4c31041e9bd2669f0636066bd1b5feb0/ipmi-help1.PNG)

* From there, you will click ``Launch Console``. When you start this up initially, there will not be a device to boot. While in the console, you will go to ``Virtual Media`` ==> ``Virtual Storage``, and will use the default (Device1). You need to access the following path: ``\\rackstation2.cyber.local\CYBER-SHARE\ISOS\S22``, and then pull down the  VMware-VMvisor-Installer-7.0.0 ISO file.
* Once you've done that, go back to Device1 and change ``Logical Drive Type`` to ``ISO File`` and select that file. Click **Plug in** once you've completed those steps. You will once again go to ``Virtual Media`` but select ``Virtual Keyboard`` instead of storage.
* Restart the box using the Power Control tab. Once restarted, click F11 using that keyboard to access the boot menu, where you can later select ``UEFI: ATEN Virtual CDROM YSOJ``. 
* You will be met with the VMware ESXi 7.0.0 Installer, in which the next portion of this milestone can begin.

### VMware Installer/Management Network Configuration
* After you get that installer, you will do a bit of waiting while things load, but when prompted between two drives (Samsung and Micron), choose the smaller of the two drives (Micron). You will be asked to set some options afterward-- you will rely on defaults _but_ make sure you use a strong root password when prompoted. Using F11 (if your keyboard doesn't work, go for Virtual Keyboard), proceed with ESXi Installation.
* Once completed, go back to ``Virtual Storage`` and click ``Plug Out``. You will reboot the server (again), and in the console, you should see something like: 
![](https://github.com/DLyman2022/SYS350/blob/2f41d0e76c777a386a0cae43984beab744a5459b/Screenshots/supermicro2.PNG)

* Using F2 on the virtual keyboard, enter your previously made root credentials when prompted so you can begin the configuration process. First, go to Configure Management Network ==> IPv4 Configuration. By default, it may be set to Dynamic-- change it to Static IPv4 to set your IP, Subnet, and Default Gateway. 
   - Realistically, you only have to set the IPv4 Address, but if your Subnet Mask and Default Gateway differ from the Hypervisor/Network Assignments, you may need to change those.
* Otherwise, you only need to change the hostname to super(X), where X is your hypervisor number (1, 2, 3, 4, 5, et cetera). You will restart the network, and travel to super(X).cyber.local to use the ESXi User interface. 

### Uploading ISO + Adding Datastores 
* Following that link and putting in the root credentials you set, you should be greeted by the following page: 
![](https://github.com/DLyman2022/SYS350/blob/2f41d0e76c777a386a0cae43984beab744a5459b/Screenshots/screenshot1.PNG)
* On the top-left of the image, the **Navigator Tab** will become your best friend. For this portion, you want to click it to expand it and select ``Storage`` and then ``Datastores``. Below is an image to show essentially the 'main hub' for the next few sections.

![](https://github.com/DLyman2022/SYS350/blob/fac88cc768827f61c906a6fa1693cb56a35b2939/Screenshots/super.PNG)

* In ``Datastores``, you will rename datastore1 to ``datastore1-super(X)`` (Depending on what X is for you, it could be 1, 5, 7, et cetera). There will also be a new datastore that you want to name ``datastore2-super(X)``, make sure it is configured to have VMFS6 if it's not already set. If for some reason there are options, choose the Samsung SSD, make sure you use the full disk and not just sections of the disk, and finish creating the datastore.

* Once created, traverse to it, click ``Datastore Browse``, and create an empty directory named **isos**. Using \\rackstation2.cyber.local\CYBER-SHARE\ISOS\S22, we are going to pull two more files down by uploading them to datastore2.
* The two files we need are the ``pfSense-CE-2.5.2-RELEASE-amd64`` and ``xubuntu-21.10-desktop-amd64`` ISO files. They will be a part of the isos directory, which you move the files to if you didn't create the directory first for datastore2.
 
### Dealing with VSwitches/Portgroups/Internal Networks
* This portion is a lot shorter than the others, only relying on us creating a new Virtual Internal Switch, and Port Group. Going back to the Navigator Tab (top-left), you will click ``Networking`` and only focus on the first two tabs: ``Port Groups`` and ``Virtual Switches``.
* First and foremost, we will deal with ``Virtual Switches``. Click that tab, and you will be presented with an option to add a new standard virtual switch. All that needs to be done is make sure you name it 350-Internal and stick with most default options. 
* After that, you can add the port group by doing the ``Port Group`` tab, naming it 350-Internal, while setting the Virtual Switch option to the 350-Internal Switch you created previously. 

###  Creating pfSense VM/Initial Configuration (Part 1 of 2) 
* Once again, we will need to use the Navigator Tab, and select the ``Virtual Machines`` tab, and click ``Create/Register VM``. Since we are working with the pfSense iso for this one, we will create this VM with the following settings: 
  * When selecting compatibility, choose ESXi 6.5, click "Other" for the Guest OS family
  * When selecting the version, choose FreeBSD (64-bit)
  * When selecting storage, put this on datastore2
  * Put at least 2 GiB (Gigabytes) of RAM (2000 MB)
  * Under Hard disk 1, maximize the options and select Thin Provision over Thick Provision  
  * Add a second network adapter, putting the first on VM Network and the second on 350-Internal.
  * CDROM should use the ISO file and point to the pfSense ISO.
  * If done correctly, it should look like this: 
![](https://github.com/DLyman2022/SYS350/blob/2491c69da5ac4e606bc1267703a2f5991a875c22/Screenshots/pf.PNG)

* Afterwards, the pfSense installation process will begin. After it has been completed, _but_ before you reboot, change the CD Drive to ``Host Device`` rather than the ISO you used to create it. You will be required to take a snapshot and call it ``Base``, in case anything bad happens. 

*** 

* Once this has been completed, the firewall needs to be configured-- to the extent that we can without going to the GUI. As far as things go, the firewall should be like this: 
  * em0 should have a basic Foster DHCP address that was created much earlier. If your interfaces aren't assigned already, make sure WAN is em0 and LAN is em1.
  * For WAN/em0, set a static IP (Using 192.168.3.X, where X is a number you choose) with a /24 Subnet. Set the gateway to 192.168.3.250 when prompted.
  * For LAN/em1, set the static IP to 10.0.17.2 with a /24 Subnet-- but make sure you select no for DHCP at this point in time. The rest of the configuration will begin after we start configuring management (mgmt1).
 
### Configuring Management (mgmt1)
 * Roughly the same setup as the pfSense VM-- we will access it the same way through the Navigator Tab. The requirements for this box are as follows: 
   * Set the CPU count to 2 (Default is 1) 
   * 30 GiB with Thin Disk Provision (Default is Thick Provision) 
   * 5 GiB of RAM
   * Set it to VMNetwork when installing
   * Of the choices, select Minimal Installation
   * When making accounts, which I only did for champuser the first time around... make them generic accounts, nothing fancy. 
   * It should look like this (in ESXi): 



### Wrapping up pfSense Configuration (Part 2 of 2)