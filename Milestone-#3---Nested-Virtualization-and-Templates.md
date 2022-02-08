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

![](Screenshots/Milestone3/nested1 config.PNG)  

This will also be performed on two other boxes named nested2 and nested3 respectively. The only change beyond hostname are changing the IP addresses to 10.0.17.30 and 10.0.17.40 to represent nested2 and nested3. The only other thing for this part of the milestone is going back to ESXi as our root user and editing the port group for 350-Internal to 'Accept' for ``Promiscuous mode`` and ``Forged Transmits``.

### SYS350 Datacenter (Adding Nested1, 2 and 3)
* With our slim number of 

### Creating VM, Make it a template, and then an OVA

### Milestone 3 Reflection 