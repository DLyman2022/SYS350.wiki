## Summary of work 
For this lab, think of the majority of what is being done is the physical aspects-- there isn't really a lot to say about this one otherwise. There were multiple objectives to complete, which included, but were not necessarily limited to: 
1) Physically attach cables to the tower 
2) Plug in the USB with xUbuntu loaded onto it (You can either do F2 for the BIOS, or F8 specifically for the boot menu) 
3) Run the installer until it tells you to remove the USB 
4) Network the box to have internet (192.168.1.24X (X being the number of your machine), 192.168.1.250 for the gateway and DNS of 8.8.8.8 or 1.1.1.1 to make sure you can install Chrome Remote Desktop. 
5) Once networked, make sure an external computer can connect to it before unplugging the system
6) Once into your named box through Chrome Remote Desktop (CRD) (mine was lyman-sys350), begin unplugging what you connected to the tower (Power cable, Mouse + Keyboard, Ethernet) and plug it back into the main terminal.
7) Make sure main terminal has correct networking again
8) On the named machine, deploy OpenStack like it says here: [OpenStack](https://ubuntu.com/openstack/install)
9) Connect to it through the browser once you have ran through each individual step that it mentions

It was a bit tedious getting everything to run completely smooth, but it more or less was a test on patience overall.  


## How to deploy OpenStack
Without so much as a hitch, I was able to get OpenStack installed without any issues whatsoever... the only issues were actually getting things physically connected. The commands to make the magic happen: 
```
sudo snap install microstack --devmode --beta
sudo microstack init --auto --control
microstack launch cirros -n test 
```
Some of the commands may take a few minutes, so hang tight while those finish. Afterward, though, all you need to do to actually access the Dashboard @ https://10.20.20.1 is run the following command: 

```sudo snap get microstack config.credentials.keystone-password```

There will be a long generated password for you to use, in conjunction to the username "admin". Trying to access that page took a bit of time (you have to wait for either the ```microstack init``` or ```microstack launch cirros``` to finish before you can properly access it. Upon a successful login, the dashboard will look like the following: 

![image](https://user-images.githubusercontent.com/54783242/156220818-1a45f609-4b9e-43aa-a686-3633a4790d94.png)


