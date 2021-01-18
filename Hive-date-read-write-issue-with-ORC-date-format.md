When reading hive external tables that are built on ORC format, the date(date datatype) values before 1583-01-01 (Julian/ Gregorian) are getting converted to  (Gregorian Julian/) date . Apparently this is a library implementation issue: when Hive writes ORC files, it uses the Java library that converts dates before 1583/01/01 from Gregorian to Julian calendar. The C++ ORC reader uses a C library, which does not perform the conversion and uses the proleptic Gregorian calendar. Please refer to 

                      
              Ex:    Hive converts 1575-12-14   to 1575-12-04 when written to ORC format and vice versa with read.
          

-   https://issues.apache.org/jira/browse/ORC-27 for more details. 
                 
Solution : Implement cloudera new patch Fix Version/s: 1.5.9, 1.6.3, 1.7.0
