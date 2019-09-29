# Compiling MsPASS from source code
## Requirements
MsPASS assumes it will be running under some flavor of unix.  This includes MacOS and various flavors of unix running on all current generation HPC systems.   This may work on newer versions of Windows that coexist with Ubuntu, but at this writing it is unknown if that is feasible.  
You will to be sure the system has two things installed before trying to install MsPASS from source code:
1. A C++ compiler that supports the C++11 and higher standards.   Unless you have something really ancient this C++11 standard should automatically be supported.  
2.  The cross platform build system called cmake.  If you do not have it installed it an open source package available [here](https://cmake.org/) 