##  Preliminaries
## When you might want to build a local copy
Anyone planning serious development with MsPASS aiming to extend the package will find a local copy useful for testing and debugging.  
Cases of particular note that would benefit from building a local copy are:

1. If you want to use tools that are not part of the standard development docker container you will definitely find building
local copy helpful.  For example, if you use any IDE for python development you will likely find it faster to prototype new algorithms by building a local copy.
2.  If you are aiming to adapt a set of legacy code in a compiled language (i.e. C/C++ or FORTRAN) working with a local copy will almost certainly be advantageous.   

## Limitations
This instructions here are aimed primarily at building a local copy that will not use the parallel schedulers (i.e. Spark and DASK).  In general we recommend developing prototype processing functions that can be reduced to a python function call that implements the algorithm.  We show in related documentation how to parallelize any such function with Spark or Dask and to use MsPASS decorators to add additional MsPASS features. 

Unless you are a MongoDB expert we recommend local development utilize an instance of MongoDB running in the MsPASS container with docker.   Instructions for launching the MsPASS container and docker are found [here](https://github.com/mspass-team/mspass/wiki/Using-MsPASS-with-Docker).  We note that most will want to run MongoDB mounting a local file system to contain the data files maintained by MongoDB.  Use this incantation found in the url noted above:
```
docker run --name MsPASS -d -p 27017:27017 --mount src=`pwd`,target=/home,type=bind wangyinz/mspass
```
where details will vary with your situation - see the above url link for context.   The key point is you can use that step to avoid the painful process of installing MongoDB on your system.  

## Requirements
MsPASS assumes it will be running under some flavor of unix.  This includes MacOS and various flavors of unix running on all current generation HPC systems.   This may work on newer versions of Windows that coexist with Ubuntu, but at this writing it is unknown if that is feasible.  

You will to be sure the system has two things installed before trying to install MsPASS from source code:
1. A C++ compiler that supports the C++17 and higher standards.   Unless you have something really ancient this C++17 standard should automatically be supported.  On linux systems you will be fine if you use any reasonably recent version of the gcc compiler suite.  For MacOS any version of Xcode currently supported by Apple should satisfy this constraint. 
2.  You will need the cross platform build system called cmake.  If you do not have it installed already, Here is an open source package available [here](https://cmake.org/)  There are binary packages available for most flavors of modern unix and MacOS   In the worst case it can be built from source code.  On MacOS I (glp) found it necessary to launch the CMake MacOS "Application, which is a GUI front end for CMake on MacOS.  Follow the instructions found by clicking on the Menu item Tools->How to Install for Command Line Use.
3.  You will need to be running a version of python 3.  MsPASS will not work with a python 2 interpreter.  We suggest anaconda as it includes prebuilt versions of most scientific libraries.   In our experience the "invididual" version is sufficient for development work on a local copy of MsPASS.

# Download mspass
If you haven't already done so, download the source code for mspass from github.  In a terminal window running a unix shell cd to the directory where you plan to install mspass.  Then enter the standard command: 
```
git clone git@github.com:mspass-team/mspass.git
```
which will give you a working copy of the repository.  In the future we expect to have formal releases and this procedure will change.
# Running cmake
First, the user should recognize that we use cmake as a configuration tool.  You will use the traditional unix make utility to drive compilation and linking needed to build MsPASS from the source code you just downloaded.   We use a common organization for larger packages in which we keep the source code isolated from the binaries.   We recommend calling the top of this tree "build" and placing it at the top of the mspass source code tree.  Specifically, assuming your shell is at the top of the mspass tree (i.e. in the mspass directory) type the following into your terminal window:

cd cxx

mkdir build

cd build

ccmake ..

The last command should bring up a curses based terminal window form.  On the first entry type c in the window to do an initial configuration.   When that completes, you may want edit some of the configuration parameters, but you will almost certainly want to change CMAKE_INSTALL_PREFIX an appropriate location for your system.   When finished type c in the window.  You will then see output of cmake as it checks for required features and builds unix makefiles.  If it fails you will need to do the usual sorting through the error log to troubleshoot the problem. 
When cmake run successfully in the same top level "build" directory type 

make

and wait for compilation to complete.  As always in compiling a package this may require some troubleshooting if anything fails.   

