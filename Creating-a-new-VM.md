Creating a template Ubuntu VM for the CI/CD process can be a little tricky due to Jenkins and VMWare Workstation 16 Player.   

1. Create VM
    * if you're going to build mlpack, you'll want at least 10GB RAM (4GB RAM otherwise) and 4 CPUs
    * I allocated 20GB for hard disk
2. Update VM software
3. Add shared folder capability
    * Virtual Machine Settings > Options > Shared Folders
    * Always Enabled = ON
    * Add
        * Name = SharedFolder_Guest
        * Host Path = /home/matt/SharedFolder_Host (Create this on the host and give others permissions to create and delete files!)
        * Attributes: Enabled = ON , Read-only = OFF
4. Run in terminal:
```
sudo apt-get update
sudo apt-get install openssh-server
```