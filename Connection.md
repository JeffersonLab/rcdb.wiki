```python
db = RCDBProvider("sqlite:///example.db")
```

RCDBProvider is an object that holds database session and provides connect/disconnect functions. It uses connection strings to pass database parameters to the class. It also also carry functions to manage run condition and other RCDB data.


The functions usually return database model objects (described right in the next section).
Additional manipulations over this objects could be done with SQLAlchemy (described later).

For now we consider to use MySQL and SQLite databases. The connection strings for them are:

```
mysql://user_name:password@host:port/database
sqlite:///path_to_file
```

***(!)*** Note that because SQLite doesn't have user_name and password, it starts with three slashes ///.
And thus there are 4 (four) slashes `////` in an absolute path to file.
```
sqlite:////home/user/example.db
```


More about connections could be found in [SQLAlchemy documentation](http://docs.sqlalchemy.org/en/rel_0_9/core/engines.html#database-urls%20SQLAlchemy%20documentation)


In the example above class constructor is used to connect to database. But there are more connection functions:

**python**

```python
# Create provider without connecting
db = RCDBProvider()

# Connect to database
db.connect("sqlite:///example.db")

# check connection and get connection string from provider
if db.is_connected:
    print "connected to:", db.connection_string

#disconnect from DB
db.disconnect()
```

**C++**

```c++
// Connect has RAII approach 
Connection con("mysql://rcdb@hallddb/rcdb");

// Get event_count for run 10173
auto cnd = prov.GetCondition(10173, "event_count");
```

**(!)** In some cases the ```connect``` function doesn't really connect to database (for lazy initialization features). Thus, *connect* function raises exceptions if the connection string has wrong format or there is no required libraries in the system. But if there is no physical connection to MySQL or there is no such SQLite file, ***the function doesn't guarantees to raise errors***. The errors are raised on first data retrieval in such case. (The function is more or less the same for all APIs)

