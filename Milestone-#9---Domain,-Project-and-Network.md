# Milestone 9
### Summary + Reflection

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

### Launching an instance 