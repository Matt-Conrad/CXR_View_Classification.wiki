<p align="center">
    <img src="https://github.com/Matt-Conrad/CXR_View_Classification/blob/master/miscellaneous/images/DesktopApp.png">
</p>

Since there are 3 implementations of the app, there are many ways to build and run it:
- Python implementation
   1. Run source code
   2. Run pre-built file-based executable
   3. Run pre-built folder-based executable
   4. Build and run file-based executable
   5. Build and run folder-based executable
- C++ implementation
   1. Run pre-built executable
   2. Build using QMake and run the resulting executable
- Combined implementation
   1. Run Python source code with pre-built C++ shared libraries
   2. Build C++ side using individual g++ commands and run Python source code
   3. Build C++ side using provided Makefile and run Python source code
   4. Build C++ side using CMake and run Python source code

NOTE: Pre-built executables and shared libraries are compiled on Ubuntu 20.04 so they may only work on that OS. Additionally, scripts for building are targeted toward Ubuntu/Linux users.