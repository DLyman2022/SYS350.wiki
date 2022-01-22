### Prerequisites before starting
* You have the login credentials for super-ipmi (check the email labelled "SYS350 Creds")
* Since we are likely dealing with viewportal, you are able to access it through basic means such as **https://super-ipmi(your-number).cyber.local** (If your number was 1, it would be super-ipmi1.cyber.local, and so on).

### Summary of work done
For this milestone, we start by installing ESXi on a SuperMicro Server. After we get that portion out of the way, we go over four (or so) individual 'portions' that detail what needs to be done in order for the milestone to be complete. The four portions (in no particular order) involve configuring ESXi, the datastores, and internal virtual networks and switches. From there, we will create a VM for our pfSense firewall, and a VM for our xUbuntu Desktop. Both VMs will get base snapshots for the future, which will also act as 'backups' were our VMs to fail for whatever reason.

### Configuration of ESXi on SuperMicro
* This part will include multiple parts, including the VMware Installer portion, and the Management Network Configs. 

### ESXi GUI/UI
* This portion includes our new access point (https://super(X).cyber.local), and how to upload the ISO(s).

### VSwitches, Portgroups, and Internal Networks
* This part will be very straightforward as there isn't much to report about it at this moment.

### Creating pfSense VM + Configuration (Part 1)


