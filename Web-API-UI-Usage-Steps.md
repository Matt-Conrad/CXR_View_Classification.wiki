## Web API/UI Usage steps for local machine or local VM

Here are the steps for deploying the model from the source code:
 1. Clone the git repository onto your computer: 
    ```
    git clone https://github.com/Matt-Conrad/CXR_View_Classification.git
    ```
 2. Start the desired server configuration by running: ```engineSetup.sh SERVER_TYPE SERVER_ACCESS``` where:
   - SERVER_TYPE is the type of server you want to set up. 
      - ```flask``` if you're trying to do the standalone Flask server
      - ```gunicorn``` if you're trying to do the standalone Gunicorn server running the Flask app
      - ```nginx``` if you're trying to do the Nginx/Gunicorn server pair
   - SERVER_ACCESS is the type of access for the server
      - ```localhost``` if you only want the server to be accessible by the machine it's running on
      - ```network``` if you want the server to be accessible by any machine on the network
 3. You now have a running server or server pair. Run ```pythonSetup.sh source``` to set up a python virtualenv, activate it, and use the send_script.py script to send a DCM file over HTTP to the endpoint: ```python send_script.py IP_ADDRESS:PORT```. Make sure you have all or at least part of the *NLMCXR_dcm* folder in *CXR_View_Classification/datasets* (you can unpack the *NLMCXR_subset_dataset.tgz* and rename it to *NLMCXR_dcm*).
   - ```IP_ADDRESS``` equals:
      - ```127.0.0.1``` if ```localhost``` was specified in step 2
      - Server's IP address if ```network``` was specified in step 2
   - ```PORT``` equals:
      - ```5000``` if ```flask``` was specified in step 2
      - ```8000``` if ```gunicorn``` was specified in step 2
      - ```80``` if ```nginx``` was specified in step 2

## Web API/UI Usage for AWS Elastic Beanstalk
 1. Clone the git repository onto your computer: 
    ```
    git clone https://github.com/Matt-Conrad/CXR_View_Classification.git
    ```
 2. Go to an AWS Elastic Beanstalk console > "Environments" Tab
 3. Click "Create Application". Enter an application name.
 4. In the "Platform" section, set "Platform" = "Python", set "Platform branch" = "Python 3.6 running on 64-bit Amazon Linux", and set "Platform version" = "2.9.7"
 5. In the "Application code" section, select "Upload your code" and upload the */CXR_View_Classification/Python/Engine/aws_deploy/aws_deploy.zip* file. This zip contains all of the code from the *aws_deploy* folder.
 6. Select "Create environment" and wait for the environment to have Status: OK

<p align="center">
    <img src="https://github.com/Matt-Conrad/CXR_View_Classification/blob/master/miscellaneous/images/awsConfig1.png" width="700">
</p>

<p align="center">
    <img src="https://github.com/Matt-Conrad/CXR_View_Classification/blob/master/miscellaneous/images/awsConfig2.png" width="700">
</p>

AWS running after configuration

<p align="center">
    <img src="https://github.com/Matt-Conrad/CXR_View_Classification/blob/master/miscellaneous/images/awsRunning.png" width="700">
</p>

 7. To test the web API directly, use the *send_script.py* script as instructed in step 3 of *Web API Usage for local machine or local VM*. You can also use the web UI by going to *http://hostname:80/upload*. 

<p align="center">
    <img src="https://github.com/Matt-Conrad/CXR_View_Classification/blob/master/miscellaneous/images/webUi.gif" width="700">
</p>