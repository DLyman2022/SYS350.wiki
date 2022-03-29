# Milestone 9
### Summary + Reflection

### Prerequisite 1 
Some quick prerequisites require (1) Wiping and (re)installing Microstack, and enabling (2) IP Forwarding on our Microstack boxes. To learn/figure out how to wipe the box, please refer to the following [here ](https://github.com/DLyman2022/SYS350/wiki/Milestone-%238.1---OpenStack-Tutorials), where learning to install (or reinstall) can be found [here](https://github.com/DLyman2022/SYS350/wiki/Milestone-%237.1---OpenStack-Deploy). Enabling IP Forwarding, however, will be shown below!

### Enabling IP Forwarding (Prerequisite 2) 
To enable IP forwarding, use the following command on the instance of Microstack:

```sysctl -w net.ipv4.ip_forward=1```

Make sure that you edit ```/etc/sysctl.conf``` to make certain that the changes survive a system reboot. A commented line in that file that would show up like ```#sysctl -w net.ipv4.ip_forward=1```-- it just needs to be uncommented and, generally, that should fix it. 

### Creating a new domain with an admin user
This is generally straightforward (if you refer to [Milestone 8](https://github.com/DLyman2022/SYS350/wiki/Milestone-%238.1---OpenStack-Tutorials) ), but just to show how to create a named domain of our chosing (for example, if you're called Jackson, you would name the domain **jackson**. In my case, here's how the command went: 

```openstack --insecure domain create --description "Damion's Domain" damion```

In the case that you run into any authentication errors, make sure you have done two things. Firstly, in the GUI, download the .sh file (in our case, we should be looking for an admin-rc.sh file). Afterward, you should be running the command ```source ~/Downloads/admin-openrc.sh``` while putting your admin credentials in so that everything is technically 'in sync'. 

Anytime you are going to run openstack commands, you will want to run the source command. 

Then, to both add an admin user and a role, you will want to run (with the admin user being <yourname>-adm):

```
openstack --insecure user create --domain damion --password <password> <admin user>
openstack --insecure role add --domain damion --user-domain damion --user <admin user> admin
``` 

We will want to follow this up with the commands/code to enable multi-tenancy 

### SSH Keypair

### Networking

### Security Groups

### Launching an instance 