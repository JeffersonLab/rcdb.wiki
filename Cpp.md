## RCDB C++ API overview

C++ API allows one to read RCDB condition values for the run. It doesn't provide possibility of run selection queries at this point. Also it requires C++11 to compile. 

C++ api is located in [$RCDB_HOME/cpp](https://github.com/JeffersonLab/rcdb/tree/master/cpp) directory. 

## Installation

TL; DR; version:  

RCDB is header only library, no build step needed. Just include RCDB headers. 

In order for your code to build ensure flags/configuration:

* has stdc++ lib and at least c++11 support: 
```-std=c++11 -lstdc++```

* For MySQL ```RCDB_MYSQL``` is defined and mysql-connector includes and libs are there (use mysql_config):
``` -DRCDB_MYSQL `mysql_config --libs --cflags --include` ```

* For SQLite ```RCDB_SQLITE``` is defined and libsqlite3 is linked:
``` -DRCDB_SQLITE -lsqlite3 ```


The simplest example with SQLite support

```bash 
> gcc $RCDB_HOME/examples/simple.cpp -o simple -I$RCDB_HOME/cpp/include/ -std=c++11 -lstdc++ -lsqlite3 -DRCDB_SQLITE 

> ./simple sqlite:////path/to/db/rcdb.sqlite 10452
```

with MySQL support:
```
> gcc $RCDB_HOME/examples/simple.cpp -o simple -I$RCDB_HOME/cpp/include/-std=c++11 -lstdc++ -DRCDB_MYSQL `mysql_config --libs --cflags --include`

> ./simple mysql://rcdb@hallddb.jlab.org/rcdb 10452
```

---

The build scripts outputs binaries to the same directory to the ```lib``` and ```bin``` folders. 

If $RCDB_HOME/environment.\<your shell\> script was sourced, it adjusts LD_LIBRARY and PATH variables to the output. 

C++ API requires C++11 in order to compile. This means that probably minimum GCC version to be used is 4.8. 

Build options:

* ```with-mysql=false```/```true``` - build API without or with MySQL support. Without MySQL, RCDB would work with SQLite 
only. 
* ```with-tests=false``` - don't compile unit tests. 

## Dependencies

#### Ubuntu

* MySQL ```libmysqlclient-dev``` or ```libmariadbclient-dev```
* SQLite ```libsqlite3-dev```

```sudo apt-get install libmariadbclient-dev libsqlite3-dev -y```

## Getting values

The example shows how to get values from RCDB:

```cpp
// Connect
Connection con("mysql://rcdb@hallddb/rcdb");

// Get event_count for run 10173
auto cnd = prov.GetCondition(10173, "event_count");

// Check event_count has a value for the run
if(!cnd) {
   std::cout<< "event_count condition is not set for the run"<<std::endl;
   return;
}

// Get value!
event_count = cnd->ToInt();
```

Here is the list of condition ToXXX functions and what values they are for:

```cpp
int ToInt();                           /// For int values
bool ToBool();                         /// For bool or int in DB
double ToDouble();                     /// For Double or int in DB
std::string ToString();                /// For Json, String or Blob
time_point<system_clock> ToTime();     /// For time value
rapidjson::Document ToJsonDocument();  /// For JSon document

rcdb::ValueTypes GetValueType();       /// Returns the type enum
```

## Examples

Examples are located in [$RCDB_HOME/cpp/examples](https://github.com/JeffersonLab/rcdb/tree/master/cpp/examples) folder. To build them use `with-examples=true` scons flag:

```bash
cd $RCDB_HOME/cpp
scons with-examples=true #...
```

After examples are built they are located in `$RCDB_HOME/cpp/bin` directory named as `exmpl_<...>`

<br>

**List of examples:**

* [simple.cpp](https://github.com/JeffersonLab/rcdb/blob/master/cpp/examples/simple.cpp) - Simple condition readout
* [get_trigger_params.cpp](https://github.com/JeffersonLab/rcdb/blob/master/cpp/examples/get_trigger_params.cpp) - Versatile data readout example. It includes:  
     * Reading conditions
     * Working with JSON serialized objects
     * Getting RCDB stored files contents
     * Working with config file parser
* [write_conditions.cpp](https://github.com/JeffersonLab/rcdb/blob/master/cpp/examples/write_conditions.cpp) - Writing conditions to RCDB from C++. It includes:  
     * Using WriteConnection
     * Adding condition values of different types




