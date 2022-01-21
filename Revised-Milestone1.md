### Prerequisites before starting
* You have the login credentials for super-ipmi (check the email labelled "SYS350 Creds")
* Since we are likely dealing with viewportal, you are able to access it through basic means such as **https://super-ipmi(your-number).cyber.local** (If your number was 1, it would be super-ipmi1.cyber.local, and so on).

### Summary
For this milestone, we start by installing ESXi on a SuperMicro Server. After we get that portion out of the way, we go over four (or so) individual 'portions' that detail what needs to be done in order for the milestone to be complete. The four portions (in no particular order) involve configuring ESXi, the datastores, and internal virtual networks and switches. From there, we will create a VM for our pfSense firewall, and a VM for our xUbuntu Desktop