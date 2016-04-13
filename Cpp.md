##RCDB C++ API overview

C++ API allows one to read RCDB condition values for the run. It doesn't provide possibility of run selection queries at this point. Also it requires C++11 to compile. 

##Installation

TL; DR; version:
C++ api is located in [$RCDB_HOME/cpp](https://github.com/JeffersonLab/rcdb/tree/master/cpp) directory. C++11 is required. To compile run scons

```
cd $RCDB_HOME/cpp
scons
```

---

The build scripts outputs binaries to the same directory to the ```lib``` and ```bin``` folders. C++ API requires C++11 in order to compile. This means that probably minimum GCC version to be used is 4.8. 

Build options:

* ```with-mysql=false```/```true``` - build API without or with MySQL support. Without MySQL, RCDB would work with SQLite only. 
* ```with-tests=false``` - don't compile unit tests. 

##Getting values

