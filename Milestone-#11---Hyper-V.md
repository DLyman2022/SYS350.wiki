# Milestone 11 (Hyper V)
## Summary/Reflection

### Installing HyperV + Management Tools
This portion of the lab was somewhat time-consuming because I haven't done this that often. The gist of what is happening here is that our ESXi installs will be overwritten by Windows Datacenter. For some of us, there was a need to plug in USBs with UEFI installs of Windows Datacenter/Server 2019-- for others, this step didn't need to be taken. We then follow this up with powering off our Super server and then powering it back on. When the server boots up, as I had to use the virtual console, use the virtual keyboard, and continue hitting F11 until you see something similar below: (Go for the UEFI: KingstonDataTraveler 3.0 in this case!)

![image](https://user-images.githubusercontent.com/54783242/162870428-53176db0-f65c-432d-b8a3-4e4344c355fd.png)

From this point, you will want to make sure that you select Windows Datacenter/Server 2019, deleting any partitions on the smaller drive (essentially having to get rid of all partitions in my case). Eventually, Windows will be installed and you will be able to set up your Administrator account, and you should be able to log in (assuming you don't set up the wrong password). Make sure you (for good measure), rename the system to your super# (if your # is 7, for example, rename to **super7**). 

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

### Creating/Configuring Windows 11 Host 

