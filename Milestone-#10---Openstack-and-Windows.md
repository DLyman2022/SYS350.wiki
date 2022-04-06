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

I would find it wise to make sure that you follow the next document, in regards to the [Virtual Machine Manager](https://yooniks9.medium.com/openstack-create-windows-server-2016-2019-image-vmdk-part-ii-d4f24c880632)

### Importing Windows Image
