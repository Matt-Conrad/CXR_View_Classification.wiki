This guide explains how to set up the CI/CD pipeline using Jenkins on Ubuntu 20.04. 

1. Following [these instructions](https://www.jenkins.io/doc/book/installing/linux/) install Jenkins:
```
[//]: # (Install Java if not already installed)
sudo apt install openjdk-11-jdk

[//]: # (Install Jenkins if not already installed)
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