# Milestone 9
### Summary + Reflection
In this milestone, we were tasked with (if not already done) wiping our Microstack instance, reinstalling it, and then setting up IP forwarding on our instance of Microstack. Then, we were tasked with creating a new domain in openstack, creating an admin user for that domain, whilst adding a new project to that domain in the process. This also included adding member and admin roles to the project, which included the domain admin user, before creating an SSH keypair for future instances. We also had to enable multi-tenancy to specify our domain, while using our project to create new network, router, and security group in the process. Lastly, creating a set of instances was a big goal, namely a cirros instance and a bullseye instance. I didn't really risk using the GUI as I am still not familiar with it, so I focused on remaining with the command line throughout this process. 

As far as this summary/reflection goes, considering the following message above, the only other issues involved:
1) Private key complained it was too open, therefore I _had_ to change it to be 600 over 644 with chmod.
2) Floating IP was not setting correctly (individually, that is), so I had to associate it from the GUI when doing so within the command line didn't work
3) Sometimes it would fail if you got rid of known_hosts (either accidentally or on purpose). This would cause you to have to reinstall/reconfigure the machine.

As for Openstack 'being free'-- while this is by all means technically true, sometimes there are indeed disadvantages. vSphere feels friendly with their GUI over Openstack-- Openstack is nice but vSphere feels a little better as it's more straightforward. I do, however, enjoy the Openstack CLI experience over the GUI. Overall, it's free and therefore you should expect it to have that 'free experience' in which it's nothing too crazy and unexpected _but_ don't have hopes that are too high-- and don't be surprised when certain things do not work as you expect them to. 

### Prerequisite 1 
Some quick prerequisites require (1) Wiping and (re)installing Microstack, and enabling (2) IP Forwarding on our Microstack boxes. To learn/figure out how to wipe the box, please refer to the following [here ](https://github.com/DLyman2022/SYS350/wiki/Milestone-%238.1---OpenStack-Tutorials), where learning to install (or reinstall) can be found [here](https://github.com/DLyman2022/SYS350/wiki/Milestone-%237.1---OpenStack-Deploy). Enabling IP Forwarding, however, will be shown below!

### Enabling IP Forwarding (Prerequisite 2) 
To enable IP forwarding, use the following command on the instance of Microstack:

```sysctl -w net.ipv4.ip_forward=1```

Make sure that you edit ```/etc/sysctl.conf``` to make certain that the changes survive a system reboot. A commented line in that file that would show up like ```#sysctl -w net.ipv4.ip_forward=1```-- it just needs to be uncommented and, generally, that should fix it. (See below)

![image](https://user-images.githubusercontent.com/54783242/160629125-22c3d1be-6434-48a6-b06d-82fe5413edac.png)


### Creating a new domain with an admin user
This is generally straightforward (if you refer to [Milestone 8](https://github.com/DLyman2022/SYS350/wiki/Milestone-%238.1---OpenStack-Tutorials) ), but just to show how to create a named domain of our chosing (for example, if you're called Jackson, you would name the domain **jackson**. In my case, here's how the command went: 

```openstack --insecure domain create --description "Damion's Domain" damion```

![image](https://user-images.githubusercontent.com/54783242/160629257-6748b9da-c96a-4177-ab4a-c6b81507d25c.png)

In the case that you run into any authentication errors, make sure you have done two things. Firstly, in the GUI, download the .sh file (in our case, we should be looking for an admin-rc.sh file). Afterward, you should be running the command ```source ~/Downloads/admin-openrc.sh``` while putting your admin credentials in so that everything is technically 'in sync'. 

Anytime you are going to run openstack commands, you will want to run the source command. 

Then, to both add an admin user and a role, you will want to run (with the admin user being <yourname>-adm):

```
openstack --insecure user create --domain damion --password <password> <admin user>
openstack --insecure role add --domain damion --user-domain damion --user <admin user> admin
``` 

![image](https://user-images.githubusercontent.com/54783242/160629617-0ec76e96-af45-49d1-b34f-f8e02bed5204.png)

![image](https://user-images.githubusercontent.com/54783242/160629687-d7c3788c-9078-4c0b-93a9-d06cce866967.png)


We will want to follow this up with the commands/code to enable multi-tenancy so that we can login with our domain rather than running the default:
```
sudo bash -c 'cat > /var/snap/microstack/common/etc/horizon/local_settings.d/_10_enable_multidomain_support.py' << EOF

OPENSTACK_KEYSTONE_MULTIDOMAIN_SUPPORT = True

EOF
#(run Ctrl+D)
sudo snap restart microstack.horizon-uwsgi
```

After restarting microstack, you should be able to go to the GUI to login to the domain through the login dashboard. Afterward, we will want to create a new project _in_ that domain named "SYS350", which will require the following command: 

```
openstack --insecure project create --domain damion SYS350
```

![image](https://user-images.githubusercontent.com/54783242/160632402-5ccfcba6-bd39-45c4-b72f-7b6429b80361.png)

After this, we will need to give our domain admin account permissions to this project. Use the following commands so that you can give the admin account member and admin roles to the SYS350 project:

```
openstack --insecure role add --project SYS350 --project-domain damion --user damion-adm --user-domain damion member
openstack --insecure role add --project SYS350 --project-domain damion --user damion-adm --user-domain damion admin
``` 

### SSH Keypair
Back on the GUI, you should now be able to see your project named "SYS350" when logged in as your domain admin account.

We will be able to download a new RC file regarding our SYS350 project, which we be able to use to change out project so that, using the source command, can do the following: ```source ~/Downloads/SYS350-openrc.sh```.

Afterwards, we can begin creating the SSH keypair for the sys350 project:

```openstack --insecure keypair create --private-key ~/Downloads/sys350.pem --type ssh sys350```

![image](https://user-images.githubusercontent.com/54783242/160638389-cda48cd2-0989-483c-b5e6-c4b68a16ed0e.png)


### Networking
Afterwards, we will create a new "sys350" network on our `microstack openstack` using the following command(s) to make it happen:

```
openstack --insecure network create sys350
```
![image](https://user-images.githubusercontent.com/54783242/160639091-6ce0602a-a2c9-48c2-bc70-479924212531.png)

This will then have us assign a subnet that we will name `sys350subnet` to the network using the following: (For reference, our subnet will be 172.16.99.0/24)

```
openstack --insecure subnet create --network sys350 --subnet-range 172.16.99.0/24 --allocation-pool start=172.16.99.101,end=172.16.99.200 --dns-nameserver 8.8.8.8 sys350subnet
```

![image](https://user-images.githubusercontent.com/54783242/160639535-f8ef958e-8bf5-437e-8ecb-8510c6e10713.png)

Then, to make sure our network is able to get any outbound traffic, we will need to set up a router to do so. We can accomplish this with the following commands: 

```
openstack --insecure router create sys350router
openstack --insecure router set --external-gateway external sys350router
openstack --insecure router add subnet sys350router sys350subnet
openstack --insecure floating ip create external
```

From here, we will move to the Security Groups section. 
### Security Groups
For the next part of this, we will need to have set up security groups to allow inbound SSH, ICMP, and also RDP. That can be accomplished using the following commands: 

```
openstack --insecure security group create sys350securitygroup
openstack --insecure security group rule create --remote-ip 0.0.0.0/0 --dst-port 22:22 --protocol tcp --ingress sys350securitygroup
openstack --insecure security group rule create --remote-ip 0.0.0.0/0 --dst-port 3389:3389 --protocol tcp --ingress sys350securitygroup
openstack --insecure security group rule create --remote-ip 0.0.0.0/0 --protocol icmp --ingress sys350securitygroup
```

The first command creating that security group, and then the other commands creating inbound rules for SSH, RDP, and ICMP in the process. This section isn't that terribly long, so now that this has concluded, we shall begin to launch an instance in the next section!

### Launching an instance 
To begin, we are going to run the following to create a cirros instance:

```
openstack --insecure server create --flavor m1.small --image cirros --network sys350 --key-name sys350 sys350-cirros1 
```

![image](https://user-images.githubusercontent.com/54783242/160642633-43054508-4a4d-458d-81d5-9d5a34729a13.png)


And then, we can assign a floating IP by issuing the following commands:

```
IP=$(openstack --insecure floating ip list | tail -n 2 | head -n 1 | awk '{print $4}')
openstack --insecure server add floating ip sys350-cirros1 $IP
```

Which we will then follow up by attaching a security group to the instance: `openstack --insecure server add security group sys350-cirros1 sys350securitygroup`.

This should, 'by proxy', allow us to connect to our instance using SSH with the sys350 keypair using the following command: `ssh cirros@10.20.20.131 -i ~/Download/sys350.pem`

Note the following before continuing (just because this happened to me):
1) Because both boxes were sharing a floating IP at one point, the 'cirros@10.20.20.131' will be different-- that's just the way that I approached it. So another way of approaching this is thinking about it as cirros@10.20.20.xxx (xxx being the IP associated)
2) You may get a public key error if you use the wrong IP-- please check the instances/floating IP section to get the correct IP from your GUI. 

Without further ado, this is what it should look like: 

![image](https://user-images.githubusercontent.com/54783242/160644814-ebbb1e77-4f1e-4d40-b37f-81e92495104c.png)

We will do the same thing but for a different image, namely a bullseye image. The image should be downloaded from [here](https://cloud.debian.org/images/cloud/bullseye/latest/debian-11-generic-amd64.qcow2) first (preferably on your microstack/openstack box). 

Then follow this up with the following commands to make this be uploaded to your sys350 project:

```
openstack --insecure image create --disk-format qcow2 --min-disk 8 --min-ram 512 --file ~/Downloads/debian-11-generic-amd64.qcow2 --public bullseye
```

![image](https://user-images.githubusercontent.com/54783242/160646205-37fb8264-626a-4b0c-bdb7-307f3a1e4370.png)

Running the same set of commands as we did with cirros, we should be able to get it up and operational (hopefully):

```
openstack --insecure server create --flavor m1.small --image bullseye --network sys350 --key-name sys350 bullseye
openstack --insecure server add floating ip bullseye $IP
openstack --insecure server add security group bullseye sys350securitygroup
```

After this, you should be able to SSH into the box using: `ssh debian@10.20.20.131 -i ~/Downloads/sys350.pem` (.131 can be an IP that it sets for you in the GUI)

Note the following when sshing into the box:
1) You may run into an error similar to this: 

![image](https://user-images.githubusercontent.com/54783242/160649063-cf14c2b5-1631-45d7-bac6-2d6d35c413cc.png)

This can remedied one of two ways (personally): (A) chmod the .pem to 600 rather than 644-- this is if it complains that it is too open. Or (B), this can be done if you get the error above, run `ssh-keygen -f "/home/lyman/.ssh/known_hosts" -R "10.20.20.131"` (or whatever the IP is)

Afterward, loading into the debian box should look similar to this: 

![image](https://user-images.githubusercontent.com/54783242/160650325-c6d00f28-209f-4658-b8d1-6a63f242754e.png)
