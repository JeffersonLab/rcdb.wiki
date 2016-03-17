To experiment with the examples of this page one can download daily recreated SQLite database:
https://halldweb.jlab.org/dist/rcdb.sqlite

Using connection string:  
```
sqlite:///<path to file>/rcdb.sqlite
```

Or connect to readonly mysql:  
```
mysql://rcdb@hallddb.jlab.org/rcdb
```


### Selecting runs

Selecting runs is pretty easy:
select_runs

```
import rcdb
db = rcdb.RCDBProvider("mysql://rcdb@hallddb.jlab.org/rcdb")
result = rcdb.select_runs("@is_production")
```