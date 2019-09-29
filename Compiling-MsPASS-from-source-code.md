# Compiling MsPASS from source code
## Requirements
MsPASS assumes it will be running under some flavor of unix.  This includes MacOS and various flavors of unix running on all current generation HPC systems.   This may work on newer versions of Windows that coexist with Ubuntu, but at this writing it is unknown if that is feasible.  
You will to be sure the system has two things installed before trying to install MsPASS from source code:
1. A C++ compiler that supports the C++11 and higher standards.   Unless you have something really ancient this C++11 standard should automatically be supported.  
2.  The cross platform build system called cmake.  If you do not have it installed it an open source package available [here](https://cmake.org/)  On MacOS cmake can be installed with package managers like fink and macports.  It may be available on linux platforms through similar package managers.   Please update this wiki section if you can provide specifics.

You may want to install [boost](https://www.boost.org/) manually following instructions on their web site.   The cmake configuration we supply should automatically fetch and install boost later, but we've seen that process throw errors in some situations.   If that happens follow the [boost installation instructions](https://www.boost.org/doc/libs/1_71_0/more/getting_started/unix-variants.html) and try again.
## Download mspass
If you haven't already done some, download the source code for mspass from github.  The exact command is:


