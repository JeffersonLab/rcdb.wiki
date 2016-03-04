####1. Get rcdb

RCDB svn is:

https://halldsvn.jlab.org/repos/trunk/online/daq/rcdb/rcdb


####2. Set environment

There are *environment.<your shell>* scripts, which automatically set
environment variables for the of rcdb

```bash
source environment.bash
```

The script:

- sets ***$RCDB_HOME*** - to RCDB root directory,
- appends ***$PYTHONPATH*** - with $RCDB_HOME/python
- appends ***$PATH*** - with rcdb bin folder


####3. Database connection

One needs so called "connection string" in order to connect to database. For now we consider to use MySQL and SQLite databases. The connection strings for them are:

The main database is considered to be MySQL in counting house. The connection string is:

***MySQL***  
```
mysql://user_name:password@host:port/database
```


***SQLite***
```
sqlite:///path_to_file
```

**(!)** Note that because SQLite doesn't have user_name and password, it starts with three slashes ///.
And thus there should be four slashes //// in absolute path to file.

```
sqlite:////home/user_name/rcdb.sqlite.db
```



```
mysql://rcdb:<pwd>@host_name/rcdb
```

SQLite database snapshot is also available:

```
/u/group/halld/Software/rcdb
```


#### 4. Experimenting
To experiment with RCDB and examples below, there is create_empty_sqlite.py script in $RCDB_HOME/python folder.
The script creates empty sqlite database. The usage is:

```bash
python $RCDB_HOME/python/create_empty_sqlite.py path_to_database.db
```
