# Milestone 10
### Summary + Reflection
For the summary portion, this lab had us create a sysprepped base image of Windows (Specifically Windows Server 2019), which required us to a KVM-based Virtual Machine Manager. The image was then uploaded to Openstack, before being turned into an instance. Additionally, I was able to run the instance towards the end, which also required a floating IP, attaching it to the security group, and then RDP into it (the Windows instance). 

Now, this next part is a two-part reflection:

1) This involves issues that I had-- and personally there weren't many, but using PowerISO was unfortunate, so it did make me do the two CDROMs instead. Otherwise, the only other issue was working with Openstack later on because, unforuntately, trying to create the initial image made my terminal hang-- checking it on the GUI showed that it was either (A) Queued or (B) Saving. I ended up waiting about 10 minutes for this to work correctly. It hindered the progress moving forward, but was not ultimately difficult. 

2) As far as other experiences go, this was tedious but not impossible. Compared to VMWare/vCenter/vSphere, things could have been a lot smoother, especially not being able to do linked clones. Ultimately-- it's not harder, it just (in my experience) takes much longer. 


### KVM VM Manager 
Installing a KVM-based Virtual Machine Manager requires the following commands:

```
sudo apt install qemu-kvm libvirt-daemon-system libvirt-clients bridge-utils virtinst virt-manager

sudo systemctl is-active libvirtd
```

Follow this up with `sudo usermod -a -G kvm <username>` to add the user to the KVM/libvirt group. For this to apply, you will likely have to A) Restart your box or B) Log in and Log out (personally... run option B first, and then run option A if option B doesn't work.) After that, you should be able to use the Virtual Machine Manager.

### Creating the Windows Image 
To begin, download the [Windows Server 2019 ISO](https://www.microsoft.com/en-us/evalcenter/evaluate-windows-server-2019), [VirtIO Drivers](https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso), and the [PowerISO Application](https://www.poweriso.com/download.php). If you choose to use PowerISO, follow the documentation linked below so that you can edit the ISO file to include the VirtIO Drivers to your Windows Server using the application:

[PowerISO Instructions](https://yooniks9.medium.com/openstack-create-windows-server-2016-2019-image-iso-29d9ec877a3b)

Due to what I ended up hearing through the grapevines of SYS350, I did not use PowerISO. What I did do, however, was add a second CDROM to the instance when it became necessary to do so, so that the Windows ISO and VirtIO Drivers would be able to be connected to the instance at the same time. 

I would find it wise to make sure that you follow the next document, in regards to the [Virtual Machine Manager](https://yooniks9.medium.com/openstack-create-windows-server-2016-2019-image-vmdk-part-ii-d4f24c880632). 

When going through, you should add a pool for the directory in which your Windows Server ISO is, or move it based on where the ISO has access to a given pool. In some cases, the guest OS may not be correct (i.e, you need Server 2019, but it detects Server 2016 instead), so you may have to set it manually. Windows Server 2019 will have:
1) 2 CPUs
2) 4096 MB (~4 GB) of Memory
3) At the minimum, 25 GBs of allocated raw storage, and make sure to select customize config before you install _and_ before you select finish. 
4) Additionally, you will have to (A) Go to the SATA disk to change the disk bus to VirtIO, (B) Change the network adapter to VirtIO, and (C) Attach another CDROM so that the drivers can be attached and installed correctly when booting up the system.  
   * In Custom config/installation, you will do NetKVM ==> 2k19 ==> amd64 | viostor ==> 2k19 ==> amd64 | vioscsi ==> 2k19 ==> amd64

After booting it up (again), and installing it (make sure you look above... it isn't just there for looks! It will help in this process!), you can either run through it with or without running `sconfig`-- you can definitely pull off most of what is asked through Windows Server Manager, but `sconfig` definitely helps, too! The tasks here are to:
1) Change Timezone to match the time on your main computer, just because it should be the same across all machines, inside and out (not always true, but for my case, it would be!)
2) If you can't pull this off in Windows Server Manager, also using `sconfig` to set updates to manual only. 
3) Personally, I was able to pull this step off using the Windows Server (2019) and Powershell: (Run `Enable-NetFirewallRule -name RemoteDesktop-UserMode-In-TCP`). To actually allow remote connections, you should be able to enable it in Windows Server, but also searching for it from the `Start` menu, going to `Settings`, and then searching for remote desktop should also allow you to allow those connections.
4) Run `Set-ExecutionPolicy Unrestricted` (You can also run `Get-ExecutionPolicy` if you're not sure what it is already set to)
5) VirtIO Drivers can be found somewhere in the system (look at the two CDROMS)-- look for `virtio-win-gt-x64` and run through the installer (should also be included in the walkthrough) 
6) In the same location, find and run an installer named `virtio-win-guest-tools`.
7) Look for cloudbase-init installer (may not already be on the system-- otherwise download [cloudbase-init](https://cloudbase.it/downloads/CloudbaseInitSetup_Stable_x64.msi) from here). When you get to an option to check, make sure there is a checkmark on `Run Cloudbase-Init service as LocalSystem`.
8) Afterwards, check both options at the end so that 1) the installer creates an image and 2) it runs a Sysprep to shut down the VM when it is finished. 

### Importing Windows Image/Creating Windows Server Instance with Openstack 
Using our SYS350 project, we will use the following commands to upload the Windows 2019 Server image with that particular project in the Openstack Environment.

```
sudo cp /var/lib/libvirt/images/win2019.img ~/Documents/ #(Note: Might be called win2k19.img) 
sudo chown <name>:<name> ~/Documents/win201k.img 
source ~/Downloads/sys350-openrc.sh (or SYS350, depending how it was made) 
openstack --insecure image create --disk-format raw --min-disk 20 --min-ram 512 --file <path-to-image-you-created> --public win2k19 (or, in my case, server2019)
```
(See below for what that looks like):

![image](https://user-images.githubusercontent.com/54783242/161996216-af9924b1-0d18-448e-b619-13d73d7c7de9.png)


Creating a floating ip that can be used by Windows 2019 Server: `openstack --insecure floating ip create external`

Now using Openstack commands, you will want to create a server instance, a flavor (basic ones like m1.small/m1.medium/etc don't seem to work with my system for these... not entirely sure why). Also, add it to the security group and then associate/assign the floating IP to the Windows Server:
```
openstack --insecure flavor create --ram 4096 --disk 30 --vcpus 2 mediumsys350
openstack --insecure server create --flavor mediumsys350 --image winsrv2019 --network sys350 --key-name sys350 server19-instance 
openstack --insecure server add security group server19-instance sys350securitygroup 
openstack --insecure server add floating ip server19-instance <floating-ip> #(Note: Check the GUI if you're not sure what this is)
```

Grabbing the password by decrypting the administrator password used with sys350.pem requires the following: 
```
nova --insecure get-password "sys350-server19instance" 2>/dev/null | base64 -d | openssl rsautl -decrypt -inkey ./sys350.pem
```

Using that admin password, you should be able to use it for RDP Login for the Windows Server instance-- and while I'm sure this can be done differently, I used Remmina for RDP by doing the following:
```
sudo apt-add-repository ppa:remmina-ppa-team/remmina-next 
sudo apt update
sudo apt install remmina-plugin-rdp remmina-plugin-secret
```

Once completed, use the floating IP assigned to your instance, use the username "Admin" and the password you decrypted, and then you should be all set to go! (It should look similar to this:)

![image](https://user-images.githubusercontent.com/54783242/162005841-e1a04528-0607-453e-a005-f4bacb0f1a95.png)
