Medical images in the form of DICOM files can have tags such as laterality (0020,0060), view position (0018,5101), and patient orientation (0020,0020) that describe the orientation of a patient. However, this tag is not always there or this tag can have incorrect values. Examples of these issues can be seen in the image set from [NLM History of Medicine](https://openi.nlm.nih.gov/faq#collection), which is the image set used in the cited paper. Thus, this automatic classifier can be used to label all of these images.

<div style="text-align:center">
    <img src="https://github.com/Matt-Conrad/CXR_View_Classification/blob/master/miscellaneous/images/Technologies.png" width="600" />
</div>

The main purpose of this project was to learn about a wide range of technologies and concepts and how to integrate them into one large project. Using this paper's algorithm as the core of the project, I utilized the following technologies and concepts to build the application and web API:
 - PostgreSQL (Python package: psycopg2, C++ library: libpqxx) to organize the metadata, features, and labels of all of the downloaded images
 - Qt for building multi-threaded
 - NumPy for most calculations in Python
 - Pydicom Python library and DCMTK C++ library for working with DICOM files
 - Flask for designing the web API and web app
 - Amazon Web Services (AWS) Elastic Beanstalk for deploying the Flask app to the cloud
 - Gunicorn and Nginx to securely deploy the Flask app web API to a local virtual machine
 - OpenCV for image processing in both Python and C++
 - pytest for writing an automated suite of unit tests
 - Boost for configuration file handling in C++
 - Armadillo for matrix operations in C++
 - mlpack for dataset manipulation and machine learning in C++
 - Object-Oriented Concepts: Inheritance (including multiple), Encapsulation, Polymorphism, Abstraction, Coupling & Cohesion
 - ctypes Python library for wrapping C++ functionality
 - UML class diagram for modeling system
 - PyInstaller for building Python implementation into an executable
 - g++, Make, QMake, and CMake build tools for building C++ executables and shared libraries
 - VMware Workstation for testing on local virtual machines
 - Proper logging using Python's built-in logging library and spdlog C++ library
 - Git: Large File Storage, Submodules
 - Python packaging and deployment to PyPI
 - Multi-threading using QThreadPool and the standard thread library
 - Downloading dataset: Qt for C++ and requests library for Python
 - Github Issues for bug and task tracking
 - Jenkins for CI/CD
 - Shell scripting (Bash)
 - HTML, CSS, JavaScript for web UI using bootstrap, cornerstone, and AJAX technologies