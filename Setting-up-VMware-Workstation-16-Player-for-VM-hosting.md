This guide goes through the steps for setting up VMware Workstation 16 Player for VM hosting on Ubuntu 20.04

<p align="center">
    <img src="https://github.com/Matt-Conrad/CXR_View_Classification/blob/master/miscellaneous/images/vmwareWorkstation.png" width="400">
</p>

1. Go to [this page](https://www.vmware.com/products/workstation-player/workstation-player-evaluation.html) and download the ```.bundle``` file
2. Once downloaded, change the permissions and execute:
```
sudo chmod a+x VMware-Player-16.1.2-17966106.x86_64.bundle
sudo ./VMware-Player-16.1.2-17966106.x86_64.bundle
# Install build essential as VMware requires it
sudo apt install build-essential
```
3. Open VMware Player and go through set up steps
4. Go through [these steps](https://github.com/Matt-Conrad/CXR_View_Classification/wiki/Creating-a-new-VM) to create a new VM to use and store it in a snapshots folder (see instructions). This snapshots folder will be used by the Jenkins CI/CD pipeline.
5. Install libaio:
```
sudo apt install libaio1
```
6. Set up vmrest, with username and password (i.e. Matt-Conrad)
```
vmrest -C
```
7. Run vmrest: 
```
vmrest
```

<p align="center">
    <img src="https://github.com/Matt-Conrad/CXR_View_Classification/blob/master/miscellaneous/images/vmrest.png" width="800">
</p>