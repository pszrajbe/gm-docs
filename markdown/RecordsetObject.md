# RecordsetObject

[RecordsetObject]{style="font-weight: bold;"} is an item in the
DisplayedObjects collection that consists of a recordset with geometry
(e.g. a legend entry in the map view).

[Typelib:]{style="font-weight: bold;"} PView     [ProgID:
]{style="font-weight: bold;"}GeoMedia.RecordsetObject

+----------------------------------------+-----------------+----------+
| Properties:                            |                 |          |
+----------------------------------------+-----------------+----------+
| Count                                  | Long            | r        |
+----------------------------------------+-----------------+----------+
| GeometryFieldName                      | String          | r/w      |
+----------------------------------------+-----------------+----------+
| Recordset                              | Object          | r/w      |
+----------------------------------------+-----------------+----------+
| Type                                   | String          | r        |
+----------------------------------------+-----------------+----------+

 

+-----------------------+----------------------------------------------+
| Methods:              |                                              |
+-----------------------+----------------------------------------------+
| IsEqual               | \[in\] Object Object,\                       |
|                       | \[out\] Boolean pEqual                       |
+-----------------------+----------------------------------------------+
| IsMember              | \[in\]Object pObject,\                       |
|                       | \[out\] Boolean pMember                      |
+-----------------------+----------------------------------------------+
| Remove                | \[in\] Object pObject                        |
+-----------------------+----------------------------------------------+
