# Milestone 2
### Summary 
This milestone had us install Windows Server 2019 and configure (plus install) AD and DNS to that server. Additionally, VCenter was installed, with licenses being assigned to both VSphere and VCenter. Domains (firstname.local) were also created, and VCenter was also given SSO Integration using our domains. The Windows 2019 also got sysprepped, and we took base snapshots to make sure they can be cloned later for any newly created system. I will later describe any difficulties in the reflection portion at the end. 

### Uploading the ISOs using SSH and wget
This portion requires us to go to the super(X).cyber.local, log in (as usual) on mgmt1. We need to enable SSH to continue:
