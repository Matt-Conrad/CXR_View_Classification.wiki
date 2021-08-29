This guide explains how to set up the CI/CD pipeline using Jenkins on Ubuntu 20.04. 

<p align="center">
    <img src="https://github.com/Matt-Conrad/CXR_View_Classification/blob/master/miscellaneous/images/jenkinsPipeline.gif" width="800">
</p>

1. Following [these instructions](https://www.jenkins.io/doc/book/installing/linux/) install Jenkins:
```
# (Install Java if not already installed)
sudo apt install openjdk-11-jdk

# (Install Jenkins if not already installed)
wget -q -O - https://pkg.jenkins.io/debian-stable/jenkins.io.key | sudo apt-key add -
sudo sh -c 'echo deb https://pkg.jenkins.io/debian-stable binary/ > \
    /etc/apt/sources.list.d/jenkins.list'
sudo apt-get update
sudo apt-get install jenkins
```
2. Start the Jenkins service:
```
sudo systemctl start jenkins
```
3. Go to http://localhost:8080 and follow the instructions for setup and account creation. I installed suggested add-ons.
4. Create a job with the following:
* Item Name = CXR Classify Local
* Item Type = Multibranch Pipeline
* Display Name = CXR Classify Local
* Description = Pipeline for the local repository for the CXR Classify project
* Add Source > Git
    * Be sure to clone this git repo to local first
    * Project Repository = Local folder of git project (```/home/matt/Documents/CXR_View_Classification/``` in my case)
* Discard old items = Selected
    * Max # of old items to keep = 25
5. Save
6. Go to Dashboard > CXR Classify Local > Credentials > Folder, and add a domain named "CXR_Classify" with description as "The domain for the CXR Classification project"
7. Go to the Add Credentials tab (in the CXR Classify Local domain and not global) and add the following credentials:
* Credentials for Ubuntu VM
    * Kind = Username with password
    * Username = username for Ubuntu VM account (i.e. "matt")
    * Password = password for Ubuntu VM account (i.e. "password")
    * ID = vm-ubuntu-credentials
    * Description = Credentials used for the Ubuntu VM for the CXR Classify project
* Credentials for vmrest APIs
    * Kind = Username with password
    * Username = username for vmrest account
    * Password = password for vmrest account
    * ID = vmrest-credentials-for-cxr-classify
    * Description = These credentials are for Jenkins to use in Pipeline to make requests to the vmrest API for controlling VMware VMs for the CXR project

<p align="center">
    <img src="https://github.com/Matt-Conrad/CXR_View_Classification/blob/master/miscellaneous/images/credentials.png" width="600">
</p>

8. Install jq and sshpass so installation.sh can use these packages: 
```
sudo apt update
sudo apt install jq
sudo apt install sshpass
```
9. Run ```cppSetup.sh build``` and ```combinedBuild.sh cmake``` in the miscellaneous folder in order to set up the C++ packages on the Jenkins machine so it has the proper libraries to build it.
10. Create a local shared folder (i.e. "/home/matt/SharedFolder_Host")
11. After following [these instructions](https://github.com/Matt-Conrad/CXR_View_Classification/wiki/Creating-a-new-VM) there should be a VMware folder (/home/matt/vmware) and an adjacent snapshots folder (/home/matt/vmwareSnapshots). Along with the one from the previous step (/home/matt/SharedFolder_Host), these 3 folders need to have their permissions changed. Go to Properties > Permissions > Others Access = "Create and delete files"
12. Maybe install vmware-tools desktop
13. Using visudo give jenkins user sudo privileges