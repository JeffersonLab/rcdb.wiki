While ccdb like shell is still in progress, you can introspect and manipulate with run conditions using '''rcnd''' tool.
The tool is added to the PATH after environment.bash(csh) from RCDB_HOME folder is sourced. It is, actually, placed
in the same place as the environment.bash.


(!) '''rcnd''' doesn't offer all possible data manipulations



<syntaxhighlight lang="bash">
> export RCDB_CONNECTION=mysql://rcdb@localhost/rcdb
> rcnd --help                            # Gives you self descriptive help
> rcnd -c mysql://rcdb@localhost/rcdb    # -c flag sets connection string from command line
> rcnd                                   # Gives database statistics, number of runs and conditions
</syntaxhighlight>

Output
<pre>
Runs total: 1387
Last run  : 2472
Condition types total: 9
Conditions:

  components
  component_stats
...
</pre>



=== Getting condition names and info ===

To get all conditions '''-l''' or '''--list''' flags are to be used. It shows condition names, types and descriptions (if exists):
<pre>
> rcnd -l
components (json)
component_stats (json)
event_count (int) - Run events count
event_rate (float) - Events per sec.
...
</pre>


To get names only use '''--list-names''':
<pre>
> rcnd --list-names
components
component_stats
event_count
event_rate
...
</pre>

=== Getting value by the run number===
To see all conditions and values for a run:

<pre>
> rcnd 1000          # See all recorded values for run 1000
components = (json){"ROCBCAL2": "ROC", "ROCBCAL3": "ROC", "ROCBCAL1":...
component_stats = (json){"ROCBCAL2": {"evt-number": 487, "data-rate": 300....
event_count = 487
rtvs = (json){"%(CODA_ROL1)": "/home/hdops/CDAQ/daq_dev_v0.31/d...
run_config = 'pulser.conf'
run_type = 'hd_bcal_n.ti'
...
</pre>


Add name to get value of the only condition:
<pre>
> rcnd 1000 event_count
487

> rcnd 1000 components
{"ROCBCAL2": "ROC", "ROCBCAL3": "ROC"}
</pre>

=== Writing data ===

Creating condition type (need to be done once):

<pre>
> rcnd --create my_value --type string --description "This is my value"
ConditionType created with name='my_value', type='string', is_many_per_run='False'
</pre>

Where --type is:

* bool, int, float, string - basic types. float is the default
* json - to store arrays or custom objects
* time - to store just time. (You can alwais add time information to any other type)
* blob - binary blob. Don't use it if possible


Names policy (not strict at all):

# Don't use spaces. Use '_' instead
# Full words are better. So 'event_count' is better than evt_cnt
# Max name is 255 character. But please, make them shorter



Write value for run 1000 for condition 'my_value'

<pre>
> rcnd --write "value to write" --replace 1000 my_value
Written 'my_value' to run number 1000
</pre>

Without '''--replace''' error is raised, if run 1000 already have different value for 'my_value'