### Prerequisites before starting
* You have the login credentials for super-ipmi (check the email labelled "SYS350 Creds")
* Since we are likely dealing with viewportal, you are able to access it through basic means such as **https://super-ipmi(your-number).cyber.local** (If your number was 1, it would be super-ipmi1.cyber.local, and so on).

### Dealing with Console Redirection
* Using that super-ipmi website with your specified number, you will look at the creds provided in the SYS350 Creds email (namely, **cncs-sysadmin** and the associated password) to login to the Supermicro (super-ipmi) server.
* From there, go to ``Remote Control`` ==> ``Console Redirection`` ==> ``Launch Console`` 
* When in the console, you will click ``Virtual Media`` ==> ``Virtual Storage`` and use Device1. You won't be able to do anything until you access \\rackstation2.cyber.local\CYBER-SHARE\ISOS\S22, from which you should make sure you pull down the .iso for VMware-VMvisor-Installer-7.0.0 to the desktop.
* Once you have pulled the file to the desktop, you should go back to Device1 and change the ``Logical Drive Type`` to ``ISO File``, while directing it to the image file/path you pulled to the Desktop-- once you've selected it, click ``Plug in`` to begin. 
* You will want to restart the box and use the Virtual Keyboard (clicking Virtual Media again and choosing the alternate option) to hit F11 to get to the boot menu, so that you can pick the **UEFI Virtual CDROM** to boot to the installer.

### 