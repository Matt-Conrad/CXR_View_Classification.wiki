This guide explains how to set up the CI/CD pipeline using Jenkins on Ubuntu 20.04. 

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
