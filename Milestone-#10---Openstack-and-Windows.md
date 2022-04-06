# Milestone 10
### Summary + Reflection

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

After booting it up (again), and installing it (make sure you look above... it isn't just there for looks! It will help in this process!), you can either run through it with or without running `sconfig`-- you can definitely pull off most of what is asked through Windows Server Manager, but `sconfig` definitely helps, too! The tasks here are to:
1) Change Timezone to match (EST if it shows, otherwise look for UTC and select it so that the time in the system is the time in your  

### Importing Windows Image
