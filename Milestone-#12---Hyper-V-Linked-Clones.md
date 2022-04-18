# Milestone 12

### Summary/Reflection


### Preparing an Ubuntu Image
You will need to, for starters, download an Ubuntu Desktop iso and Sysprep in the process. (This can be found locally using the 192.168.3.110 address under the iso subdirectory. When creating the VM from that ISO, make sure you give it the following specifications:
1) At least 1 processor (I used at least 4 personally)
2) At least 2GBs of RAM
3) Put it on the WAN network

Otherwise, you may continue powering it on, and run through the Ubuntu Desktop installation (may take a couple of minutes once you finish continuing with additional files that it needs to download). When finished, you will need to download a script to update and sysprep your Unbuntu box (which can be found [here](https://github.com/gmcyber/480share/blob/master/hyperv-ubuntu-sealer.sh)). This will allow it to be used as a 'base' image for Ubuntu so that it can be linked to clones that are made further down the road. Once it finishes running, you can remove any files that you had added to run it and shut the instance down.

I had used HyperV rather than WAC (requiring me to go to my Supermicro machine), and using the HTML5 option.: 


### Creating Child Disk


### HyperV Powershell Commands 