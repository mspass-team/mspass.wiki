# Prerequisites
* Your C++ compiler MUST support the 2014 standard or higher
* Python 3 interpreter - cxx wrapper implementation will not work with level 2 interpreters
* Python libraries that should usually come with any Python distribution
* Perhaps obvious today, but a reasonable internet connection will be needed for the install for open source downloads

# Compile

First, checkout the [experimental python wrapper](https://github.com/wangyinz/mspass/tree/add_python_pybind11) branch. Assuming Boost and Python are installed in their default directories with corresponding environment variables set, just follow the normal cmake build steps:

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

There is an unresolved issue in how python and C define a boolean.   i.e. a python script cannot naively test the output of a C++ routine that returns a boolean and expect it to work (e.g. in an if statement).  There is no doubt a solution to this, but doing it right will require some work on the wrappers as this oddity should be hidden from users.

...
Our implementation uses pybind11.  A number of the wrapped C++ class methods return C++ (now standard) containers: std::list, std::vector, std::string, and std::set.  Most std::map containers are hidden behind the interface.  See the pybind11 documentation if you run issues with that conversion. Most of the associations with python are obvious (e.g. an std::list becomes a python list), but there may be surprises.     
```