Creating a template Ubuntu VM for the CI/CD process can be a little tricky due to Jenkins and VMWare Workstation 16 Player.

<p align="center">
    <img src="https://github.com/Matt-Conrad/CXR_View_Classification/blob/master/miscellaneous/images/VmCreation.gif" width="800">
</p>

1. Create VM
    * if you're going to build mlpack, you'll want at least 10GB RAM (4GB RAM otherwise) and 4 CPUs
    * I allocated 20GB for hard disk
2. Update VM software
3. Run this in VM terminal:
```
sudo apt-get update
sudo apt-get install openssh-server
```
3. Add shared folder capability
    * Virtual Machine Settings > Options > Shared Folders
    * Always Enabled = ON
    * Add
        * Name = SharedFolder_Guest
        * Host Path = /home/matt/SharedFolder_Host (Create this on the host and give others permissions to create and delete files!)
        * Attributes: Enabled = ON , Read-only = OFF
4. Turn off the VM and put the VM's folder that is in the VMware Player's folder (/home/matt/vmware) in an adjacent folder (/home/matt/vmwareSnapshots). This operates as a snapshot of the VM.
5. If you have Secure Boot enabled, then you may get an error message about vmmon or vmnet not being found then you need to follow [these instructions](https://askubuntu.com/questions/1312288/vmware-workstation-pro-vmmon-not-found) to sign the kernel modules so they will load:
```
sudo openssl req -new -x509 -newkey rsa:2048 -keyout MOK.priv -outform DER -out MOK.der -nodes -days 36500 -subj "/CN=VMware/"
sudo /usr/src/linux-headers-`uname -r`/scripts/sign-file sha256 ./MOK.priv ./MOK.der $(modinfo -n vmmon)
sudo /usr/src/linux-headers-`uname -r`/scripts/sign-file sha256 ./MOK.priv ./MOK.der $(modinfo -n vmnet)
sudo mokutil --import MOK.der
# Confirm a password for this MOK enrollment request.
# Reboot your machine and complete the enrollment from the UEFI console.
```
NOTE: This is assuming that you are running with a compatible kernel. For some reason only kernels 5.13.0-35-generic and 5.13.0-28-generic allow this to work. Otherwise there is an error message that doesn't allow opening of VMware. More reading into why this is the case should be done in the future, but for now this is a very important point.