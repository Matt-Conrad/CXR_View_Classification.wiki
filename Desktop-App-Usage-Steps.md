 ### Overview
This page shows how to run the setup scripts in the various paths. The setup scripts automate the library installation and configure everything.
![](https://github.com/Matt-Conrad/CXR_View_Classification/blob/master/miscellaneous/images/setupScript.gif)
<img src="https://github.com/Matt-Conrad/CXR_View_Classification/blob/master/miscellaneous/images/setupScript.gif" width="100">

After setup scripts, the user can run the app to go through the steps.

![](https://github.com/Matt-Conrad/CXR_View_Classification/blob/master/miscellaneous/images/DesktopApp.gif)

 ### For all paths
 1. Clone the git repository onto your computer: 
    ```
    git clone https://github.com/Matt-Conrad/CXR_View_Classification.git
    ```
 2. Set up Postgres if you don't already have it by running postgresSetup.sh: ```postgresSetup.sh```
 2. (OPTIONAL) Change the default configuration if you wish. 
      - The *postgresql* section contains the server host and port, desired name of the DB to be created, as well as user and password. The template is currently set up to create a DB named "db" on the localhost, so you can leave it as is or rename it if you wish. 
      - Leave the *dicom_folder* section alone as it gets filled in automatically as the app goes through the steps. You can also rename the tables that will be created.
      - You can leave the *table_info* section alone, or if you want to change the names of the tables you can here
      - Feel free to leave the *logging* section alone. For more detail, go down to the *Logging* section of this README
      - Currently the code is set up to operate with the subset. If you would like to switch to the full image set, you must change the *dataset_info* section to either be "full_set" or "subset"

 ### Python
 Here are the steps for using the app for the various paths.

 #### Running from source and building 
 1. Run pythonSetup.sh file to set up Python: ```pythonSetup.sh [arg]```
   - ```pythonSetup.sh source``` if you're going to run from source
   - ```pythonSetup.sh build``` if you're going to build the file-based or folder-based executable
 2. Activate the virtualenv: ```source CXR_env/bin/activate```
 3. (Optional) If you're going to build the executable, run ```pyinstaller [arg]``` in *CXR_View_Classification/Python/pyinstaller*
   - ```pyinstaller folder.spec``` if building folder-based executable
   - ```pyinstaller one_file.spec``` if building file-based executable
 4. Run the program:
   - ```python main.py``` in *CXR_View_Classification/Python/DesktopApp* if you're running from source
   - ```./CXR_Classify``` *CXR_View_Classification/Python/builds/dist_folder* executable for folder-based approach
   - ```./CXR_Classify``` *CXR_View_Classification/Python/builds/dist_one_file* executable for file-based approach

 #### Run pre-built folder-based and file-based executables
 1. Download and unzip the *FOLDER_NAME.zip* from the Github release
 2. Execute the *main* executable in *FOLDER_NAME* folder
   - Where FOLDER_NAME is *dist_folder* if using the folder-based executable and *dist_one_file* if using the file-based executable

 ### C++ Implementation

 #### Run pre-built executable
 1. Run the cppSetup.sh script to set up C++ libraries: ```cppSetup.sh prebuilt```
 2. Download the *cppBuild.zip* folder from the Github release and unzip it.
 3. Execute the provided executable and go through the steps.

 #### Build using QMake and run the resulting executable
 1. Run cppSetup.sh to set up C++ libraries: ```cppSetup.sh build```
 2. Build executable using qmake:
   - Create and change to build directory: cd ```mkdir CXR_View_Classification/Cpp/build && cd CXR_View_Classification/Cpp/build```
   - Create build system using qmake: ```qmake ../CXR_classify/CXR_classify.pro CONFIG+=debug```
   - Build the executable: ```make```
 3. Execute the *CXR_View_Classification/Cpp/build/CXR_classify* executable and go through the steps.

 ### Combined Implementation
 The source code for this implementation can be found in *CXR_View_Classification/Combined/DesktopApp/src*. Along with the source code, there is also a Makefile and a CMakeList.txt file in there to aid building the executables. There are 3 equivalent ways to build this code: g++ commands, Make, and CMake. 
 1. From the miscellaneous folder, run the build script with the desired argument to set up and build the shared libraries: ```combinedBuild.sh [arg]```
   - ```combinedBuild.sh download``` if you're going to download the shared libraries
   - ```combinedBuild.sh g++``` if you're going to build using the g++ method
   - ```combinedBuild.sh make``` if you're going to build using the Make method
   - ```combinedBuild.sh cmake``` if you're going to build using the CMake method
 2. (Optional) If you're going the download route, then download the *combinedSharedLibraries.zip* folder from the Github release and unzip it and store the contents in ```CXR_View_Classification/Combined/DesktopApp/build```
 3. Activate the virtualenv: ```source CXR_env/bin/activate```
 4. (Optional) If you're doing the download route, add the Qt lib to LD_LIBRARY_PATH so program can find Qt shared: ```export LD_LIBRARY_PATH="/PATH/TO/CXR_env/lib/python3.6/site-packages/PyQt5/Qt/lib:$PATH"```. Note: It has to be complete path without ```~``` shortcut.
 5. Run the app using Python: ```cd CXR_View_Classification/Combined/DesktopApp && python main.py```
