# SortKey / SortKeys

[SortKey ]{style="font-weight: bold;"}contains sort criteria that is
used by the SortPipe.

[Typelib:]{style="font-weight: bold;"} PDBPipe   [ProgID:
]{style="font-weight: bold;"}GeoMedia.SortKey

  ------------------- --------- -----
  Properties:                    
  SortAscendingFlag   Boolean   r/w
  SortFieldName       String    r/w
  ------------------- --------- -----

[SortKeys]{style="font-weight: bold;"} is a collection of
[SortKey]{style="font-weight: bold;"} objects.

+-------------------------+----------------------------------+---------+
| Properties:             |                                  |         |
+-------------------------+----------------------------------+---------+
| Count                   | Long                             | r       |
+-------------------------+----------------------------------+---------+
| Item                    | \[in\]Long Index,\               | r       |
|                         | \[out,retval\] SortKey           |         |
+-------------------------+----------------------------------+---------+

 

+-----------------------+----------------+
| Methods:              |                |
+-----------------------+----------------+
| Append                | \[in\] Object  |
|                       | pRecordset     |
+-----------------------+----------------+
| Remove                | \[in\]Long     |
|                       | Index,\        |
|                       | \[out,retval\] |
|                       | SortKey        |
+-----------------------+----------------+
