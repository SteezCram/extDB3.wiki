### SQL

Just a simple SQL Protocol.
Note it will automically convert Time/Date Datatypes to
```
[Year,Month,Day,Hour,Minute,Second]
```
There is also 2 Extra Options you can enable.
```
TEXT = Wraps Text Datatypes (not TEXT) with "<insert result>"  
TEXT2 = Wraps Text Datatypes (not TEXT) with '<insert result>'  
NULL = Convert NULL Value to objNull, otherwise it is "" by default.  
```
#

### Example
```
9:ADD_DATABASE:<DATABASE>:<DATABASE_NAME>
9:ADD_DATABASE_PROTOCOL:<DATABASE_NAME>:SQL:SQL
9:ADD_DATABASE_PROTOCOL:<DATABASE_NAME>:SQL:SQL2:TEXT
9:ADD_DATABASE_PROTOCOL:<DATABASE_NAME>:SQL:SQL3:NULL
9:ADD_DATABASE_PROTOCOL:<DATABASE_NAME>:SQL:SQL4:TEXT-NULL
0:SQL:SELECT * From PlayerSave  
0:SQL2:SELECT * From PlayerSave
0:SQL3:SELECT * From PlayerSave
0:SQL4:SELECT * From PlayerSave
```