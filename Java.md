## RCDB Java API overview

Java API allows one to read RCDB condition values for the run. It doesn't provide possibility of run selection queries at this point.


## Installation
Java API comes as sources (in Kotlin) and as ready to use Java precompiled .jar file

* Java API is located in [$RCDB_HOME/java](https://github.com/JeffersonLab/rcdb/tree/master/java) directory. 
* Precompiled jar is located in [$RCDB_HOME/java/out/artifacts](https://github.com/JeffersonLab/rcdb/tree/master/java/out/artifacts/)

---


## Getting values

The example shows how to get values from RCDB:

```java
// Connect
Connection con("mysql://rcdb@hallddb/rcdb");

// Get event_count for run 10173
auto cnd = prov.GetCondition(10173, "event_count");

// Check event_count has a value for the run
if(!cnd == null) {
   System.err.println("event_count condition is not set for the run");
   return;
}

// Get value!
event_count = cnd.toInt();
```

Here is the list of condition ToXXX functions and what values they are for:

```java
Int toInt();                           /// For int values
Bool toBool();                         /// For bool or int in DB
Double toDouble();                     /// For Double or int in DB
String toString();                     /// For Json, String or Blob
Date   toDate();                       /// For time value

org.rcdb.ValueTypes                    /// type enum
```

## Examples

Examples are located in [$RCDB_HOME/java/examples](https://github.com/JeffersonLab/rcdb/tree/master/java/examples) folder. 

<br>

**List of examples:**




