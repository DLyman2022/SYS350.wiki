# Milestone 11 (Hyper V)
## Summary/Reflection
Firstly, this milestone required an installation of Windows Datacenter 2019 onto the super server, which of course required a flashed USB drive. After it is installed, we had to install HyperV with its Management Tools onto the server (which doesn't take too long). This also required, eventually, that virtual switches for our external and internal (WAN and LAN respectively) networks before moving forward with other VMs. Afterward, this required installing Windows Admin Center (WAC), logging into it through the browser (relatively easy to do), and updating any extensions (namely Virtual Machines and Virtual Switches). Eventually a pfsense and Windows 11 box will be brought up and configured. This is a bit of an abbreviated summary, but the reflection is that I didn't have as many problems as I intended to-- but what took a bit was getting used to wiping things and using the Super server to get Windows 2019 working. Otherwise? Nothing was too crazy and it took a couple hours to make everything work as intended. 

### Installing HyperV + Management Tools
This portion of the lab was somewhat time-consuming because I haven't done this that often. The gist of what is happening here is that our ESXi installs will be overwritten by Windows Datacenter. For some of us, there was a need to plug in USBs with UEFI installs of Windows Datacenter/Server 2019-- for others, this step didn't need to be taken. We then follow this up with powering off our Super server and then powering it back on. When the server boots up, as I had to use the virtual console, use the virtual keyboard, and continue hitting F11 until you see something similar below: (Go for the UEFI: KingstonDataTraveler 3.0 in this case!)

![image](https://user-images.githubusercontent.com/54783242/162870428-53176db0-f65c-432d-b8a3-4e4344c355fd.png)

From this point, you will want to make sure that you select Windows Datacenter/Server 2019, deleting any partitions on the smaller drive (essentially having to get rid of all partitions in my case). Eventually, Windows will be installed and you will be able to set up your Administrator account, and you should be able to log in (assuming you don't set up the wrong password). Make sure you (for good measure), rename the system to your super# (if your # is 7, for example, rename to **super7**). 

(For example, a completed one would look like: 

![image](https://user-images.githubusercontent.com/54783242/163000544-d3bab371-8b1d-4d65-bc61-e47549966932.png)
) 

### Configure HyperV Network
One of the first few things we want to make sure we do is enable Remote Desktop on the server (going to `Server Manager` > `Local Server`, there is an option to enable it there). While still on Windows Server/Datacenter 2019, you want to go to `Add Roles & Features` > `Install HyperV + Remote Server Administration Tools + Hyper-V Management Tools`. Essentially, you need to run defaults for the most part. Firstly, once it has finished installation, you can launch Hyper-V Manager. Secondly, you should be able to launch the application and, looking towards the right hand side, you should see `Actions` and `Virtual Switch Manager`-- you'll want to click on that. 

Next, if not already present, add an internal and external switch-- one named HyperV-WAN and the other named HyperV-Internal. When creating the virtual network switch, create an external and internal switch that you will have to connect to your external network (more the external switch than the internal swtich-- so make sure you are selecting the proper interface). The correct external network, in my case, was something along the lines of `Intel(R) I210 Gigabit Network Connection #2`.  

### Installing WAC
In my case, there are about two ways that you can do this-- both, of course, requiring Powershell (and likely with Administrator privileges).

The first way _may_ or _may not_ work, but went a little something like:
`Invoke-WebRequest 'https://aka.ms/WACDownload' -OutFile "$pwd\WAC.msi"` 

or something similar looks like this:

```
$url = "https://aka.ms/WACDownload"
$output = "$PSScriptRoot\WAC.msi"
Import-Module BitsTransfer
Start-BitsTransfer -Source $url -Desination $output
cd C:\
msiexec /i WAC.msi
```

You may also have to firewall rules (like the following) depending on the ports that you use:
`New-NetFirewallRule -DisplayName "Allow Windows Admin Center" -Direction Outbound -profile Domain -LocalPort 6516 -Protocol TCP -Action Allow`

and

`New-NetFirewallRule -DisplayName "Allow Windows Admin Center" -Direction Inbound -profile Domain -LocalPort 6516 -Protocol TCP -Action Allow` 

Additionally, any other information can be found by relevant documentation I have done previously (found [here](https://github.com/DLyman2022/SEC-440-01/wiki/Project-%237---Windows-Admin-Center)

### Creating/Configuring pfsense
Downloading the pfsense iso can be done [here](https://www.pfsense.org/download/).

From there, you can create a new virtual machine by opening Hyper-V Manager, make sure you right-click your Hyper-V host, and then selecting `New` -> `Virtual Machine`. Anything  that doesn't get mentioned specifically can be left alone and default.

When specifying generations in the `Specify Generation` step, select `Generation 1`, and in the Installation Options step, select `Install an operating system from a bootable CD/DVD-ROM.`, select the `pfsense ISO` that you had downloaded earlier (which you may have to unzip using a program like `7zip`). Before booting the VM, make sure you have added a second network interface so that you can allow both the LAN and WAN to be assigned once pfSense is installed (also, once installed, make sure you remove the iso from the CDROM, otherwise you will be in a constant loop)

After this, once you have set the interfaces accordingly, which you can find [here](https://github.com/DLyman2022/SYS350/wiki/Milestone-%231---ESXi-and-Basic-Networking), makes sure you set LAN to be something similar to 10.0.5.1/24, and assign your WAN to the same IP you had done for Milestone 1. Unlike those instructions, make sure DHCP is turned on when prompted for LAN (using something like either .20 as your starting address or .100 as your starting address range.).

It should look something similar to this: 

![image](https://user-images.githubusercontent.com/54783242/162999318-c9d8be20-12b0-4e14-a79b-40cee7c3243c.png)


### Creating/Configuring Windows 11 Host 
You can find the ISO for Windows 11 Host [here](https://developer.microsoft.com/en-us/windows/downloads/virtual-machines/), although personally I found what I was looking for using http://192.168.3.110, where a copy of Windows 11 can be found. I unzipped it using 7zip. Similar to pfsense, Hyper-V Manager, right-clicking the Hyper-V host, and then selecting `New` -> `Virtual Machine`, where anything not mentioned specifically can be left as default.

1) Specifying Generation 1 as your Generation during that step
2) When assigning memory, make sure you do at least 4 GBs of memory. 
3) When configuring networking, use the Internal switch you created earlier on. 
4) Once you get to the step regarding `Connect Virtual Hard Disk`, make sure you include use the hard disk with your Windows 11 download. 
5) Once finished, it should boot normally _but_ you may have to do a little work inside the box to make things work properly. For example, since you enabled DHCP earlier on, the machine should already pick up an address through DHCP.

Afterwards, looking something similar to this...:

![image](https://user-images.githubusercontent.com/54783242/163000940-0ef9bef7-f2b9-4ebe-a27b-7f8cad59e798.png)

And voila! Windows 11 is up and (hopefully) running!