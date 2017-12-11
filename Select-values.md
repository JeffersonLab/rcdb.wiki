- [TL;DR; aka Too long didn't read](#tl-dr)
- [Select and filter](#select-and-filter)
- [All options](#all-options)
- [Result details](#result-details)
- [Performance](#performance)
- [From shell](#from-shell)

## TL; DR;

Fastest way to select values in 3 lines:

```python
# import RCDB
from rcdb.provider import RCDBProvider

# connect to DB
db = RCDBProvider("mysql://rcdb@hallddb.jlab.org/rcdb")

# select values with query
table = db.select_values(['polarization_angle','beam_current'], "@is_production", run_min=30000, run_max=30050)
```

```table``` will contain 3 columns ```run_number```, ```polarization_angle```, ```beam_current```. Like:

```python
[[30044,  -1.0,  UNKNOWN],
 [30045,  45.0,  PARA   ],
...] 
```

<br>

## Select and filter

The fastest designed way to get values from RCDB is by using ```select_values``` function. 
The full example is here:
[$RCDB_HOME/python/example_select_values.py](https://github.com/JeffersonLab/rcdb/blob/master/python/example_select_values.py)

The simplest usage is to put condition names and a run range:

```python
from rcdb.provider import RCDBProvider

db = RCDBProvider("mysql://rcdb@hallddb.jlab.org/rcdb")

table = db.select_values(['polarization_angle','polarization_direction'], run_min=30000, run_max=30050)

# Print results
print(" run_number, polarization_angle, polarization_direction")
for row in table:
    print row[0], row[1], row[2]
```

output:
```
30044 -1.0 UNKNOWN
30045 45.0 PARA
```

### Filter
It is possible to put [a selection query](Query-syntax) as a second argument [as in the above example](#tl-dr):

```python 
table = db.select_values(['polarization_angle'], "@is_production", run_min=30000, run_max=30050)
```

### Exact run numbers
Instead of using run range one can specify exact run numbers using ```runs``` argument

```python 
table = db.select_values(['event_count'], "@is_production", runs=[30300,30298,30286])
```

<br>

## All options

```
                                                                             # Default value | Descrition
                                                                             #---------------+------------------------------------
table = db. select_values(val_names=['event_count'],                         # []            | List of conditions names to select, empty by default
                          search_str="@is_production and event_count>1000",  # ""            | Search pattern.
                          run_min=30200,                                     # 0             | minimum run to search/select
                          run_max=30301,                                     # sys.maxsize   | maximum run to search/select
                          sort_desc=True,                                    # False         | if True result runs will by sorted descendant by run_number, ascendant if False
                          insert_run_number=True,                            # True          | If True the first column of the result will be a run number
                          runs=None)                                         # None          | a list of runs to search from. In this case run_min and run_max are not used
```

More info about select runs && get values

- [Select runs & get values](Select-runs-and-get-values) (python)  