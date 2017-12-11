TL; DR;
3 lines:

```python
from rcdb.provider import RCDBProvider
db = RCDBProvider("mysql://rcdb@hallddb.jlab.org/rcdb")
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