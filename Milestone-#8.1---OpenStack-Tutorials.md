# Milestone 8
## Summary + Reflection
This week was instruction heavy-- we just went over these [tutorials](https://ubuntu.com/openstack/tutorials). More specifically, as you will see, Tutorials 2-9 and Tutorial 12. The only thing that ended up giving me issues is my machine being down at the start of class-- it slowed down my ability to get the lab in during class (or at least, getting the work done in class). Otherwise, there isn't much to reflect about on the assignment-- everything was rather straightforward and worked at least 99% of the time!

```
sudo systemctl restart snap.microstack.horizon.uwsgi
sudo systemctl systemctl restart snap.microstack.*
```

## Tutorial 2: Components 
### Microstack snap CLI
By running the command below, you can see all instances that were launched in our last lab:
```
microstack.openstack server list --all-projects
```

![image](https://user-images.githubusercontent.com/54783242/157276513-bd5bec3e-14a0-4437-8050-9060442f946d.png)

To set an alias for microstack.openstack, you can run the following command:
```
sudo snap alias microstack.openstack openstack
```
### SQL Database service interaction
```
sudo snap get microstack config.credentials.mysql-root-password
sudo microstack.mysql -u root -p
show databases; (do this once in mysql)
```
This sequence will look like something similar below: (although they only show the last two commands in action, not the first one where we get the credentials)

![image](https://user-images.githubusercontent.com/54783242/158275665-1ea185b3-2639-4d51-b76e-4c2a1dd18953.png)
![image](https://user-images.githubusercontent.com/54783242/158275711-f35fdc90-4d94-4387-9b63-b4c1cdefb7b6.png)

Using ***exit*** should close the service once you're done. 

### Looking towards Message Queue Service 
Run this command to interact with the service:
```
sudo microstack.rabbitmqctl list_queues
```

Doing this, of course, brings up all the queues from rabbitmqctl. 
### Setting up Openstack client 
This portion will start the setup portion of the OpenStack client. This requires you to run the following commands: 
```
sudo snap install openstackclients
source ~/Downloads/admin-openrc.sh
openstack --insecure server list
```

If you are having because you may not have the admin-openrc.sh file, as your admin user... go to the GUI and log into it as admin (the one we used in Milestone 7). From there, go to Projects >> Select API Access. Following this, select Download Openstack RC File to get that script. It's an important one to have-- if you run into any authentication errors, run the source command above. 

![image](https://user-images.githubusercontent.com/54783242/158277360-08cef562-32ca-4488-92f3-c24cd461556b.png)
![image](https://user-images.githubusercontent.com/54783242/158277365-03db4adb-2576-4f8c-b552-c7a5cfdc4d44.png)

## Tutorial 3: Services
### Listing the Openstack Services 
This command will list Openstack services:
```
openstack --insecure catalog list 
```
(Which will appear as such below:)

![image](https://user-images.githubusercontent.com/54783242/158277614-b0cb2b7c-111f-4d78-88f4-239c61c06bb6.png)

### Using Keystone Service 
This helps list users: 
```
openstack --insecure user list
```
![image](https://user-images.githubusercontent.com/54783242/158278214-4a4c4748-c295-4be7-bbaa-96f261f87168.png)

### Using Glance Service 
This helps list images: 
```
openstack --insecure image list 
```
![image](https://user-images.githubusercontent.com/54783242/158278290-db870ffe-c213-4b2c-b910-6c4a22977b33.png)

### Using Neutron Service
This helps list networks: 
```
openstack --insecure network list
```
![image](https://user-images.githubusercontent.com/54783242/158278363-c261e20a-74dc-4dbf-8574-ef6fc4fb3ec8.png)


### Using Nova Service 
This helps list Hypervisors:
```
openstack --insecure hypervisor list
```
![image](https://user-images.githubusercontent.com/54783242/158278399-4d263c82-80f8-4299-967a-a75a5402ca9d.png)

### Using Cinder Service
This helps list volumes: 
```
openstack --insecure volume list
```

![image](https://user-images.githubusercontent.com/54783242/158278432-0876031d-daca-49e8-a8d9-a2eeedaa8c3a.png)

Since no volumes currently exist, it's fine that it's currently empty. 

## Tutorial 4: Dashboard 
While starting this portion, we want to change _one_ thing: Our admin password. Following the steps below should work just fine:

From the GUI, (10.20.20.1) as admin, go to admin (top right), select Settings:
![image](https://user-images.githubusercontent.com/54783242/158278921-4ff19463-e457-4b73-a33d-ae4a7c7ae748.png)

From there, you should find a page that looks like this: 
![image](https://user-images.githubusercontent.com/54783242/158278955-a6b4af1d-eb10-4b52-905a-b2b3e0c07140.png)

Using your temp password from earlier (keystone one you used to log into the GUI with using **user** ==> admin), create a new password. Afterwards, run ```source ~/Downloads/admin-openrc.sh``` to make sure the new password we set works! 

NOTE: Next sections are taken directly from Steps 3-5 from this tutorial! 
### Project Menu 

**API Access - provides information about API endpoints of OpenStack services.**

**Compute - provides access to project compute resources, such as instances.**

**Volumes - provides access to project storage resources, such as persistent block storage volumes.**

**Network - provides access to project network resources, such as virtual networks.**

### Admin Menu

**Overview - displays usage metrics across all projects.**

**Compute - provides access to global compute resources, such as hypervisors.**

**Volume - provides access to global storage resources, such as volume types.**

**Network - provides access to global network resources, such as RBAC policies.**

**System - provides access to global settings, such as quotas.**

### Identity Menu

**Projects - provides access to project accounts.**

**Users - provides access to user accounts.**

**Groups - provides access to user groups.**

**Roles - provides access to user roles.**

**Application - Credentials provides access to application credentials.**

## Tutorial 5: Templates 
### To manage images...
The first thing we need to do is download Ubuntu 20.04 LTS. (Both are found in step 2 of Tutorial 5) Afterward, we can run the following command to upload it to Glance:
```
$ openstack --insecure image create --disk-format qcow2 --min-disk 8 --min-ram 512 --file ~/Downloads/focal-server-cloudimg-amd64-disk-kvm.img --public 20.04
```
![image](https://user-images.githubusercontent.com/54783242/158279895-caac1aba-efa5-4945-8347-7abb1b71f442.png)

We can do similar things for 18.04 LTS:
```
$ openstack --insecure image create --disk-format qcow2 --min-disk 8 --min-ram 512 --file ~/Downloads/bionic-server-cloudimg-amd64.img --private 18.04
```
![image](https://user-images.githubusercontent.com/54783242/158279906-c5f5820d-a820-4613-84d8-c56e18b4dae8.png)
(Forgot to set this one to private 

### Managing/Creating Flavors: 
This involves creating flavors, or instance templates which then can be used to set up the hardware settings on a new instance:
```
openstack --insecure flavor create --ram 1024 --disk 10 --vcpus 1 myflavor
```
![image](https://user-images.githubusercontent.com/54783242/158280042-15d9a47c-9a2f-479b-b085-3fdb893577f3.png)

This command lists the flavors:
![image](https://user-images.githubusercontent.com/54783242/158280317-3dc4adad-459e-4afe-a77b-c001ebfcbe23.png)


## Tutorial 6: Identities 
### Managing Domains
To create a new domain, you will run this command: 
```
openstack --insecure domain create --description "My domain" mydomain
```
![image](https://user-images.githubusercontent.com/54783242/158280340-6a2588a6-a1a7-41a2-83c3-4c7c72ed58f1.png)

To create a new user on it, while adding it to an admin rule on the newly created domain, run these pair of commands: 
```
openstack --insecure user create --domain mydomain --password admin admin
openstack --insecure role add --domain mydomain --user-domain mydomain --user admin admin
```
![image](https://user-images.githubusercontent.com/54783242/158280435-efe1e770-c604-4290-8a05-c5a7c87836b6.png)
![image](https://user-images.githubusercontent.com/54783242/158280500-69c40bf2-1c4b-4bb3-b7f9-c1999036758f.png)

This requires us to enable multi-domain support so that the new domain can be logged into using the GUI, which requires these commands:
```
sudo bash -c 'cat > /var/snap/microstack/common/etc/horizon/local_settings.d/_10_enable_multidomain_support.py' << EOF

OPENSTACK_KEYSTONE_MULTIDOMAIN_SUPPORT = True

EOF
(run Ctrl+D)
sudo snap restart microstack.horizon-uwsgi
```
![image](https://user-images.githubusercontent.com/54783242/158280605-e9f598dc-ef88-4ad7-b13a-da4971f2a37d.png)

When you navigate to the GUI site, it should now look like this: 
![image](https://user-images.githubusercontent.com/54783242/158280648-f565a2b9-5a21-4a8b-b0ee-7bfd0e0e0701.png)

Logging in should give you a view like this (which is ok for right now!) 
![image](https://user-images.githubusercontent.com/54783242/158280716-30182119-ea7e-4dbb-a848-cb341063e5e8.png)


### Managing Roles 
Creating roles in Openstack require the following command: 
```
openstack --insecure role create _member_
```
![image](https://user-images.githubusercontent.com/54783242/158280765-a00fba78-840a-404c-99b2-3262d0849daa.png)

(This next command will list the roles): 
![image](https://user-images.githubusercontent.com/54783242/158280949-e774947d-5005-4e7a-bb65-f2a93ef37e95.png)

### Managing Projects 
To create a project, make sure to run the following: 
```
openstack --insecure project create --domain mydomain myproject
```
![image](https://user-images.githubusercontent.com/54783242/158280961-7dd48abd-6088-4d33-b4e4-0866e3bd2d34.png)

### Managing Users + Groups 
To create a user, you will want to run the following command:
```
openstack --insecure user create --domain mydomain --password mypassword myuser
```
![image](https://user-images.githubusercontent.com/54783242/158281036-a1ed9f85-e6d8-4f1b-9f57-b7c37bccc1a4.png)

Which can be listed here: 
![image](https://user-images.githubusercontent.com/54783242/158281067-405d3e16-858c-4c4e-977d-49fdae433225.png)

On the other hand, to create any groups, run the following: 
```
openstack --insecure group create --domain mydomain mygroup
```

![image](https://user-images.githubusercontent.com/54783242/158281153-29468c65-eb7f-4e6f-b621-7720f89bc57c.png)

Listing looks like this: 

![image](https://user-images.githubusercontent.com/54783242/158281220-a0e8513c-e690-42f4-80b0-4a256d13ac98.png)



### Managing Membership and Assignments 
Adding users to a group requires the following: 
```
openstack --insecure group add user --group-domain mydomain --user-domain mydomain mygroup myuser
```

While assigning a member role to a group requires:
```
openstack --insecure role add --project myproject --project-domain mydomain --group mygroup member
```

Lastly, we can finish setting up our admin user by running these commands: 
```
openstack --insecure role add --project myproject --project-domain mydomain --user admin --user-domain mydomain member
openstack --insecure role add --project myproject --project-domain mydomain --user admin --user-domain mydomain admin
```

Using your admin account through mydomain, you will follow the same means for getting the OpenStack RC File:
![image](https://user-images.githubusercontent.com/54783242/158281664-45a202fa-83de-46ca-b739-7f6006d76011.png)

Running the following commands afterwards is must:
```
mv ~/Downloads/myproject-openrc.sh ~/Downloads/admin-openrc.sh
source ~/Downloads/admin-openrc.sh
openstack --insecure server list
```

Make sure that you use the mydomain admin password rather than the one we used in the beginning.
## Tutorial 7: Multi-tenancy
NOTE: It is on by default.

### Switching to a User Account
Using the user account (myuser), download a new RC file (like we did above for admin but for myuser instead). 

![image](https://user-images.githubusercontent.com/54783242/158282091-c7a8f7d1-906e-4f3a-995b-ad966201d3d2.png)


We will then run the following command after that: 
```
source ~/Downloads/myproject-openrc.sh
```

![image](https://user-images.githubusercontent.com/54783242/158282208-b48741aa-27b0-48cb-8cb1-25d667f5a519.png)


This allows us to interact with OpenStack in the CLI as a normal user.

### Manage Tenant Resources
We will create a keypair using the Openstack client: 
```
openstack --insecure keypair create --private-key ~/Downloads/mykeypair.pem --type ssh mykeypair
```
(Partial image for security reasons)

![image](https://user-images.githubusercontent.com/54783242/158282317-ff2527d1-a8fc-4cca-b30e-7782d8f9f86b.png)

Listing the key pairs is done this way: 
```
openstack --insecure keypair list 
```

The output should look like: 

![image](https://user-images.githubusercontent.com/54783242/158282406-ab25215a-9e34-4e33-b874-d7dfeda5fb43.png)

## Tutorial 8: Network
### Display Network Topology 
(The following is taken from Step 3 of Tutorial 8):
Display Network Topology

Networks - overlay networks created on top of the physical network based on the underlying SDN platform.

Subnets - IP addressing services inside of virtual networks, including the gateway, static routes, DHCP and DNS.

Routers - connect subnets, enabling inter-tenant communication and access to networks external to OpenStack, including Internet.

Floating IPs - enable access to instances from networks external to OpenStack through the NAT mechanism.

Security Groups - are an implementation of network access control lists (ACLs), which can be used to limit access from/to instances.

### Managing Networks + Subnets 
Creating a network requires the following command:
```
openstack --insecure network create mynetwork
```
![image](https://user-images.githubusercontent.com/54783242/158282679-df635b56-7b35-42dc-aeb3-c1f3e1bcd87c.png)

Creating a subnet requires this command: 
```
openstack --insecure subnet create --network mynetwork --subnet-range 192.168.0.0/24 --allocation-pool start=192.168.0.101,end=192.168.0.200 --dns-nameserver 8.8.8.8 mysubnet
```

![image](https://user-images.githubusercontent.com/54783242/158282806-ca826bf2-ec65-4ff7-bd57-c88e4317553d.png)

To list the subnet(s): 

![image](https://user-images.githubusercontent.com/54783242/158282891-5b9a59d4-70d2-40ab-8a1f-4bca1230eb20.png)


### Managing the router(s)
To create a virtual Router, run the following OpenStack command: 
```
openstack --insecure router create myrouter
```

![image](https://user-images.githubusercontent.com/54783242/158282919-3be38c83-4421-47c8-9e00-d0d66b95e950.png)

To see the router(s) (listing them):

![image](https://user-images.githubusercontent.com/54783242/158282941-a96a4ae1-2f5e-4f67-a880-53b7eb0c1cd4.png)

When setting the external network as the gateway for new router, run the following: 
```
openstack --insecure router set --external-gateway external myrouter
```

When attaching the router to a subnet, we will want to run the following command:
```
openstack --insecure router add subnet myrouter mysubnet
```

### Managing Floating IPs
To allocate a floating IP, use the following command: 
```
openstack --insecure floating ip create external
```
![image](https://user-images.githubusercontent.com/54783242/158283131-7a0f2fb0-03be-4b37-beb7-5a19c6b5aad0.png)

Listing them requires: 

![image](https://user-images.githubusercontent.com/54783242/158283153-1ada9999-00b4-43ec-a0e5-41ee3dcd6a2c.png)

### Managing Security Groups
To create a security group: 
```
openstack --insecure security group create mysecuritygroup
```
![image](https://user-images.githubusercontent.com/54783242/158283220-cfa54170-803b-41a0-a7a7-626b9ddb3a5c.png)

Listing that same group requires: 

![image](https://user-images.githubusercontent.com/54783242/158283242-1ea42079-fff2-49c8-bdf5-ecfec61c45d9.png)


Adding a rule to the security group requires the following: 
```
openstack --insecure security group rule create --remote-ip 0.0.0.0/0 --dst-port 22:22 --protocol tcp --ingress mysecuritygroup
```
![image](https://user-images.githubusercontent.com/54783242/158283302-a8bf9e76-576d-4ec9-aa2d-e831b4e67f78.png)

Listing them requires a similar command: 
```
openstack --insecure security group rule list mysecuritygroup
```

![image](https://user-images.githubusercontent.com/54783242/158283365-00cc41df-c000-4b07-adf9-64f9a74fce76.png)

## Tutorial 9: Instances
Dealing with instances can be a bit tedious: 
### Launching Instances
This requires us to run the following command (I was actually having an issue with this one, but I will mention how to do this through the gui... this is just for when running it in the CLI...):
```
openstack --insecure server create --flavor myflavor --image 20.04 --network mynetwork --key-name mykeypair --min 2 --max 2 myinstance
```
From the GUI, however: 
1) Project ==> Compute ==> Instances
2) Launch Instances
3) Instance name (myinstance) + Count: Type 2 (or just 2) 
4) (Make sure this is Source)
5) Create new volume ==> No + click Up Arrow beside the 20.04 LTS.
6) Do the same process for myflavor!
7) Note that this will take a bit, but in the end it should look similar to this (give or take that it may be still spawning): 

![image](https://user-images.githubusercontent.com/54783242/158283901-d1ebec92-2e60-46c7-98f3-462942dbcfc2.png)

### Associating a floating IP
```
IP=$(openstack --insecure floating ip list | tail -n 2 | head -n 1 | awk '{print $4}')
openstack --insecure server add floating ip myinstance-1 $IP
```

![image](https://user-images.githubusercontent.com/54783242/158283990-846c42e5-605b-44fa-a277-ea71b95c826d.png)


### Attaching a Security Group: 
Set permissions to this file to be the following: 
```
chmod 0400 ~/Downloads/mykeypair.pem
```

Attempt to SSH using: 
```
IP=$(openstack --insecure floating ip list | tail -n 2 | head -n 1 | awk '{print $4}')
ssh -i ~/Downloads/mykeypair.pem -o StrictHostKeyChecking=no ubuntu@$IP
```

Initially, this will time out-- so we need to do one more thing:
1) Attach security group:
```
openstack --insecure server add security group myinstance-1 mysecuritygroup
```

The result of SSHing this time should look more like this: 

![image](https://user-images.githubusercontent.com/54783242/158284319-9eb7e360-fcbf-4e22-8998-760b323494f1.png)

![image](https://user-images.githubusercontent.com/54783242/158284333-e059d86b-5d23-43e5-a1d2-1ec68c6d9349.png)

To delete an instance, run:
```
openstack --insecure server delete myinstance-2
```
![image](https://user-images.githubusercontent.com/54783242/158284433-63027786-7f9f-4543-a783-aeaf52a381a6.png)

If you want to make sure it was deleted, go to the GUI and check instances:

![image](https://user-images.githubusercontent.com/54783242/158284468-2e6c28f3-2312-45b7-94b4-4db6167b9aee.png)

## Tutorial 12 Teardown 
NOTE: As the one listed in the tutorial will likely not work, run the following instead: 
```
sudo snap stop microstack
sudo snap remove --purge microstack
sudo snap remove --purge openstackclients
rm -rf ~/snap/microstack/
rm -rf ~/snap/openstackclients/
sudo reboot
```

![image](https://user-images.githubusercontent.com/54783242/158284557-55f6579d-af6c-4d5f-954f-81671d5f5f10.png)
