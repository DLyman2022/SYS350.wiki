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

It was a bit tedious getting everything to run completely smooth, but it more or less was a test on patience overall. To begin the bulk of this reflection, using those objectives as guidance of where issues came up, it feels right to mention that our lab was a bit ad-hoc and as a result, it was a learning experience for all of us. Especially since some used Super Micro, while the rest used actual computers (blank, needing a USB with an OS on them to run)-- the processes can be wildly different. 

Anyhow, the physical aspect actually took the bulk of the time (as I haven't had as many experiences with physically cabling machines in a long while) and gave me a bit of trouble. For example, not connecting the network cable correctly lead to a bit of trouble (no network, couldn't add Chrome Remote Desktop), not removing the HDMI cable when it was still attached to a part of the computer (no monitor, no way to actually install xUbuntu if I can't access the Boot Menu, and just getting a power source (no power, no way to start the lab without taking the Super Micro approach). Afterwards, going down the list of objectives: 1 through 3 took a bit of time because it needed to get booted up in two senses-- the initial setup is like any other installation process for xUbuntu, and we need to actually boot up the system before the installation can even begin. The next, 4 through 6 was slightly less tedious as I have used Chrome Remote Desktop but I had never gotten it to work officially-- however I figured out that what I needed to do is log out that box so that I could remote into it. Everything else was very straightforward and didn't give me any trouble whatsoever. 
  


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


