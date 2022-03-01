## Summary of work 
For this lab, think of the majority of what is being done is the physical aspects-- there isn't really a lot to say about this one otherwise. The objectives here were to do the following:
1) Physically attach cables to the tower 
2) Plug in the USB with xUbuntu loaded onto it (You can either do F2 for the BIOS, or F8 specifically for the boot menu) 
3) Run the installer until it tells you to remove the USB 
4) Network the box to have internet (192.168.1.24X (X being the number of your machine), 192.168.1.250 for the gateway and DNS of 8.8.8.8 or 1.1.1.1 to make sure you can install Chrome Remote Desktop. 
5) Once networked, make sure an external computer can connect to it before unplugging the system
6) Once into your named box through Chrome Remote Desktop (CRD) (mine was lyman-sys350), begin unplugging what you connected to the tower (Power cable, Mouse + Keyboard, Ethernet) and plug it back into the main terminal.
7) Make sure main terminal has correct networking again
8) On the named machine, deploy OpenStack like it says here: [OpenStack](https://ubuntu.com/openstack/install)
9) Connect to it through the browser once you have ran through each individual step that it mentions
10) Success! 


## How to deploy OpenStack