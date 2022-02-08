# Milestone 3 
### Summary 
This milestone had us update DNS entries for our three new nested VMs (nested1, 2, and 3), that we also had to create as hosts on vCenter. We were also tasked with autostarting pfSense, mgmt1, active directory (AD) box, and vCenter system-- in that order (do not do it any differently). Ubuntu and CentOS7 servers were also created as VMs, turned into templates, and then turned in OVA afterward. The reflection for this milestone will be added towards the very bottom-- otherwise, let's get started!

### "Housekeeping"
* Firstly, we want to go through with a couple of menial(ish) tasks (3 in total):
1) Using our AD box, add 3 DNS entries for our soon-to-be-created Nested VMs. If you're not sure, refer to [Milestone #2](https://github.com/DLyman2022/SYS350/wiki/Milestone-%232---AD%2C-vCenter%2C-and-SSO-Integration) to remember how. It should look similar to this when you finish:

![](https://github.com/DLyman2022/SYS350/blob/5c164ae5c0bb3e0ce9e71b72962800aea448a095/Screenshots/Milestone3/image.png)


2) In the super(X).cyber.local (ESXi) GUI, set pfSense, mgmt1, active directory (AD), and the vCenter system to Autostart (as such):
![image](https://user-images.githubusercontent.com/54783242/152899484-d6ec9e82-da61-404a-b2ed-589ad37b9838.png)

Do it in that order-- it might not matter now, but it will matter eventually.

3) Install/Configure DHCP on the AD box-- you can perform this in Powershell if you run these commands (in order): 

``Add-WindowsFeature DHCP -IncludeManagementTools`` 

``Add-DhcpServerInDC -DnsName ad350-lyman.damion.local -IPAddress 10.0.17.4`` 

``Add-DhcpServerV4Scope -Name "DHCP Scope" -StartRange 10.0.17.101 -EndRange 10.0.17.150 -SubnetMask 255.255.255.0`` 

``Set-DhcpServerV4OptionValue -DnsServer 10.0.17.4 -Router 10.0.17.2`` 

``Set-DhcpServerv4Scope -ScopeId 10.0.17.4 -LeaseDuration 1.00:00:00`` 

``Restart-service DHCPserver`` 

* Otherwise, the prerequisites have been met and we can continue to the next steps.

### Creating VM(s) + Deploying a OVF template
* Using our domain admin account, log in to vCenter. From there, go to the sys350 datacenter (folder), and right-click it-- below **New Virtual Machine** should be an option for **Deploy OVF Template**-- choose that one. 
* The URL that we got our OVF/OVA template from (using the /ova/ subdirectory) will be plugged in. From there we must use the following to create an accurate deployment from the template file:
1) Name it 'nested1' and set the compute resource to super(X).yourname.local
2) Review the details, accept the license agreements, and select Thin Provisioned Virtual Disk format + datastore2-super(X)
3) Our VM network will be 350-Internal (hostname nested1 if prompted), with a /24 (255.255.255.0) netmask, 10.0.17.2 Default Gateway, and 10.0.17.4 DNS.
4) Our Search Domain will be damion.local (yourname.local in other cases), pool.ntp.org as our NTP pool, with an ESXi root password (or otherwise...), SSH enabled, and VMFS Datastore checked. 

When finished, it should look similar to this: 

![](https://github.com/DLyman2022/SYS350/blob/5c164ae5c0bb3e0ce9e71b72962800aea448a095/Screenshots/Milestone3/nested1%20config.PNG)

This will also be performed on two other boxes named nested2 and nested3 respectively. The only change beyond hostname is changing the IP addresses to 10.0.17.30 and 10.0.17.40 to represent nested2 and nested3. The only other thing for this part of the milestone is going back to ESXi as our root user and editing the port group for 350-Internal to 'Accept' for ``Promiscuous mode`` and ``Forged Transmits``.

### SYS350 Datacenter (Adding Nested1, 2 and 3)
* With our slim number of licenses, we will need to add these new VMs to our SYS350 datacenters as hosts-- we need to power them on. Using our sys350 datacenter, we will right-click it to ``Add Host``. 
1) The hostname will need to be nested1.damion.local (or yourname.local)-- it cannot just be nested1, because you will not have any connectability. 
2) Use root creds, check and verify certificate (hit yes), and check the summary.
3) In the process, select the license associated with your box (for me, this would be Super7 license) 
4) Disable lockdown mode, and set it in the sys350 VM location.

Repeat these same steps for nested2 and nested3. 

### Creating VM, Make it a template, and then an OVA
* We will create a new base VM by getting the Ubuntu 20.04.3 ISO (found on the page before the URL we accessed for the OVF template). Store it in your datastore2 isos folder for easy access. Most defaults will work just fine, but make sure you do the following:
1) Name the VM ubuntu.20.0.4, choose Unbuntu Linux (64-bit) as the Guest OS
2) Grab the datastore ISO (datastore2) and make sure that it is thin provisioned.
* Once completed, start the box up-- you should likely get a DHCP address if you have set it up for your network. For the most part, we can set things as defaults _until_ we get to Profile setup. We want to set deployer for our name/username, ubuntu to become the server name, and a strong password for that deployer user. 
* The next screen should allow us to install OpenSSH, and then we can skip over the other lingering services and be done. Once our system has booted up-- which will take some time due to the installation-- we will be prompted to reboot. Remove the CD Drive from ISO and turn it to ``Client device``. As deployer, run the following commands:
1) sudo apt update 
2) sudo apt install open-vm-tools
3) sudo apt install perl
4) history -w -c 
5) shutdown 

You may not necessarily have to go through the full installation of these tools, as it may already have open-vm-tools and perl installed-- but run them anyway. After running the 5th step, make sure that the CD drive is now disconnected and set to the client device option, and like have done in previous milestones, take a snapshot and call it **Base**. 

From here, after our ubuntu VM has been powered off, we will right-click the VM and turn it into a template. This can be done by right-clicking on it, clicking **Template** and then selecting **Convert to Template**.

From here, we will no longer be able to manage it since it is no longer a VM-- it is a template. We are now tasked with hunting down VM Customization Specifications-- this can be found by clicking the highlighted portion and selecting the following: 

![image](https://user-images.githubusercontent.com/54783242/152912211-7d71dfd0-433d-4ede-8c8c-0d6d0f8f3729.png)

We will be able to find that option there-- we will then set a New VM Customization Specification. From there, the following settings must be applied: ![image](https://user-images.githubusercontent.com/54783242/152912625-6549e4c9-d1e0-4277-80c2-515661f7b003.png)

1) Name it ubuntu.20.04, vCenter server is vcenter.damion.local
2) Linux Guest OS ==> Enter a name in Clone/Deploy Wizard for computer name 
3) Domain name ==> damion.local, Area will be US + Location ==> Eastern. 
4) Set hardware clock to UTC, avoid using the customization script, and manually select custom settings for our Network.
5) Edit NIC1 to prompt the user for an IPv4 address when specified to do so-- don't touch IPv6 though.
6) Make sure you set primary DNS to 10.0.17.4, and a search path to add is damion.local. 
* Don't worry, if you forget to add something (say DNS server) in the setup, it's easy to fix-- but lets hope that's all you missed!)

* From here, of course, we are going to clone the template into a new ubuntu VM. We will need to right-click on sys350 in vCenter and follow through these steps:
1) Select New Virtual Machine ==> Deploy from template ==> Sys350 for Data Center ==> Select freshly made Ubuntu template
2) Select it, name it ubuntu-clone1 (or similar), select sys350 again (for the location), super7.damion.local (or super(X)) for compute resource
3) Datastore2 for storage + Thin provisioning
4) Customize operation system ==> Select ubuntu.20.04 as the custom Guest OS, and then you can set the computer name to ubuntu-clone1 as well.
5) Shouldn't need to do that much extra, but make sure you set an IP (10.0.17.X)-- the default gateway + DNS should be set previously. 
6) Check summary, and voila-- you are done with this VM

We will do the exact same process for a CentOS machine. The steps are as follows:
1) Create a new VM (centos7.2009base), CentOS 7 64-bit Guest OS + Datastore ISO for the ISO, and a thin provisioned drive/disk
2) Otherwise, the defaults will work just fine-- after this, we need to set it up for snapshotting. 

The settings should look pretty similar to this: 
![image](https://user-images.githubusercontent.com/54783242/152665027-f58b58d3-d1be-4888-94f0-ea21841ddc51.png)

After booting up, you need to start the installation process. You need to select Centos7 Install and hit enter to start the installation process. Pick the default for the language and keyboard setup. Connect our ethernet in networking (by default it is off), and make sure the hostname is set to centos7.2009, and see that the time is set correctly (Americas/New York or US/Eastern, if given the option). Otherwise, most defaults should be just fine-- just make sure you create the deployer account with a strong password, whilst making it an administrator in the process. When completed, it will be time to reboot and do the same things over again: 
1) Login as deployer and do the following:
``sudo yum update``
``sudo yum install open-vm-tools``
``sudo yum install perl``
``history -w -c``
``sudo shutdown``
2) After being shut down, make sure the CD drive is once again not connected and is set to the client device.
3) Follow this up with a base screenshot. 

We will then turn this into a template and create clone:
1) VM ==> Template ==> Convert to template 
2) Add VM Customization Specifications (name this one centos7.2009), but otherwise, the same settings follow...
3) Linux Guest OS ==> Enter a name in Clone/Deploy Wizard for computer name 
3) Domain name ==> damion.local + vcenter server of vcenter.damion.local, Area will be US + Location ==> Eastern. 
4) Set hardware clock to UTC, avoid using the customization script, and manually select custom settings for our Network.
5) Edit NIC1 to prompt the user for an IPv4 address when specified to do so-- don't touch IPv6 though.
6) Make sure you set primary DNS to 10.0.17.4, and a search path to add is damion.local. 

This, of course, leads us up to following (we have done this before for ubuntu, so it is a copy-and-paste)
1) Select New Virtual Machine ==> Deploy from template ==> Sys350 for Data Center ==> Select CentOS7
2) Select it, name it centos7-clone1 (or similar), select sys350 again (for the location), super7.damion.local (or super(X)) for compute resource
3) Datastore2 for storage + Thin provisioning
4) Customize operation system ==> Select CentOS7 (64-bit/x64) as the custom Guest OS, and then you can set the computer name to centos7-clone1 as well.
5) Shouldn't need to do that much extra, but make sure you set an IP (10.0.17.X-- I set mine to 10.0.17.67)-- the default gateway + DNS should be set previously. 
6) Check summary.

With that, you should find the VM with that IP (whether you use the same one or a different one) once the template has been deployed as a VM. 

### Milestone 3 Reflection 
As far as this lab goes, it was relatively straightforward and I figured that it was pretty mild as far as difficulty goes. Nothing went that much off course, but I had to burn a lot of time due to misconfiguration of VMs-- the main culprit being that I forgot to set a password and therefore could not connect to the necessary VMs. Each time this happened, I had to delete the VMs from the disk and then create them once more. Also, installing did burn a bit of time (albeit not much), but my DHCP server is the only thing that gave me trouble (on the CentOS7 box pre-snapshot) and burned the majority of my time. Things, of course, went exceedingly well once the obstacles had been 'hurdled'-- and I would say that the rest is history. 