- [TL;DR; aka Too long didn't read](#tl-dr)
- [Select conditions](#select-conditions)
- [Filtering](#using-queries)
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




More info about select runs && get values

- [Select runs & get values](Select-runs-and-get-values) (python)  