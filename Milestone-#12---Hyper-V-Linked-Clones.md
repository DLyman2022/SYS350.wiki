# Milestone 12

### Summary/Reflection
This milestone required us to make a couple of base images for both Ubuntu and an OS that we could choose (in my case, this was Windows 11). Eventually, linked clones will be created from them using Hyper-V. The GUI was a bit confusing, but when Powershell was not working, running the commands below made it even harder at times. Both could be a bit of a headache to use, but when you get things working better using Powershell, it feels much easier than the GUI. Compared to PyVMomi and Python-related experiences earlier in the semester, I found it to be far easier and ultimately more effective in my case. While everyone can have a differing opinion, that opinion is mine and I do not intend on changing it. 

### Preparing an Ubuntu Image
You will need to, for starters, download an Ubuntu Desktop iso and Sysprep in the process. (This can be found locally using the 192.168.3.110 address under the iso subdirectory. When creating the VM from that ISO, make sure you give it the following specifications:
1) At least 1 processor (I used at least 4 personally)
2) At least 2GBs of RAM
3) Put it on the WAN network

Otherwise, you may continue powering it on, and run through the Ubuntu Desktop installation (may take a couple of minutes once you finish continuing with additional files that it needs to download). When finished, you will need to download a script to update and sysprep your Unbuntu box (which can be found [here](https://github.com/gmcyber/480share/blob/master/hyperv-ubuntu-sealer.sh)). This will allow it to be used as a 'base' image for Ubuntu so that it can be linked to clones that are made further down the road. Once it finishes running, you can remove any files that you had added to run it and shut the instance down.

I had used HyperV rather than WAC (requiring me to go to my Supermicro machine), and used the HTML5 option to make a base checkpoint: (Hyper-V Manager --> SUPER7 --> Virtual Machine --> Right Click + Checkpoint)

![image](https://user-images.githubusercontent.com/54783242/163856939-7347047c-2b38-4e2c-83b7-b7ad301cf965.png)
 
Afterward, you will need to find your .vdhx file for the base VM and set it to 'Read-only' (as shown below in the cluttered image) under Properties for that VM:

![image](https://user-images.githubusercontent.com/54783242/163857325-c8e2f99b-79a3-4708-a7ab-46384552bdf3.png)


### Creating Child Disk
For this, I used Hyper-V Manager to create a child disk using the base Ubuntu's .vhdx file. Go to Actions --> New --> Hard Disk, and then hit next. From there, choose VHDX --> Next --> Differencing --> Next --> Set name to `sonofubuntu` (or `daughterofubuntu`, either works --> Make a new folder to put the linked clone (such as in the D:\ drive, and name it the name of the VM) --> Next --> Location of the parent (the read-only file) --> Summary + Finish. Your summary should look something similar to this:

![image](https://user-images.githubusercontent.com/54783242/163862574-9090b9c7-5dae-4108-b1ba-14cf353e09a3.png)

Once created, you will see that it has a small size (in MBs, not GBs)-- you will create a new VM using that Child Disk you created for the VM. Settings should be like normal (Refer to [[Milestone #11 - Hyper V]] for similar specifications-- these will be a sort of baseline for later. When you are asked to `Connect Virtual Hard Disk`, choose `Use an existing virtual hard disk` and track down where make the child disk. After stepping through the process, you will be able to power it on and use it as if it was the Parent VM. Since we sysprepped the machine prior to deploying this instance, nothing further should need to be done. 

### HyperV Powershell Commands 
These commands were meant to automate a number of processes regarding Hyper-V and the VMs by utilizing Powershell. (You may want to run these in an Administrator Powershell instance):

**Stopping a VM**

`Stop-VM -Name <VM Name>`

**Creating New Checkpoint**

`Get-VM -Name <VM Name> | Checkpoint-VM -SnapshotName <name for snapshot>`

**Starting a VM**

`Start-VM -Name <VM Name>`

**Changing VM's Network Adapter**

`Connect-VMNetworkAdapter -VMName <VM Name> -SwitchName <Virtual Switch Name>`

**Creating Child Disk**

`New-VHD -ParentPath <absolute parent path for .vhdx file> -Path <absolute child path .vhdx file>`

**Creating a Linked Clone** 

`New-VM -VHDPath <absolute child Path .vhdx file> -Name <virtual machine name> -MemoryStartupBytes <memory in bytes> -Generation <generation number> -SwitchName <Virtual Switch Name>`