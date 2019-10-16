# Prerequisites
* Python interpreter (either 2.x or 3.x)
* Python libraries that should usually come with any Python distribution
* Boost.python library with matching version (2.x or 3.x)

Note that Boost.python is different from the standard Boost, which only contains the headers. You may need to install it separately.

These packages are checked during the configuration phase of cmake with:

```
FIND_PACKAGE(Boost COMPONENTS python)
FIND_PACKAGE(PythonInterp)
FIND_PACKAGE(PythonLibs)
```

Depends on the version of the Boost library and Python, you may need to specify the version number of Boost.python, e.g.:

```
FIND_PACKAGE(Boost REQUIRED COMPONENTS python${PYTHON_VERSION_MAJOR})
FIND_PACKAGE(Boost REQUIRED COMPONENTS python${PYTHON_VERSION_MAJOR}${PYTHON_VERSION_MINOR})
```

# Compile

First, checkout the [boost-python](https://github.com/wangyinz/mspass/tree/boost-python) branch. Assuming Boost and Python are installed in their default directories with corresponding environment variables set, just follow the normal cmake build steps:

```
mkdir build
cd build
cmake ..
make
```

Then, you will find the the end product of the python module, `mspasspy.so`, in `build/python/`. Note that a Python module has to be a shared library instead of static library. You can use the module when starting Python from the same directory of the `mspasspy.so`, i.e.:

```
cd python
python
```

Finally, you should be able to `import mspasspy` in the Python shell, and use the module interactively.

# Potential issues

Because the Boost.python library is dynamically linked to `mspasspy.so`, it is possible that the import command fails because of the path is not correctly set. Ian has encountered this issue on a Mac, and the solution is to manually link it with 

```
install_name_tool -change @rpath/libboost_python27.dylib /usr/local/lib/libboost_python27.dylib mspasspy.so
```