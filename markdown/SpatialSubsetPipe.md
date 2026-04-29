# SpatialSubsetPipe

The [SpatialSubsetPipe]{style="font-weight: bold;"} object creates an
output recordset that contains zero or more rows from the input
recordset, and all fields from the input recordset plus an additional
field.

[Typelib:]{style="font-weight: bold;"} PPipe[  
ProgID:]{style="font-weight: bold;"} GeoMedia.SpatialSubsetPipe

+---------------------------------------+--------------------+---------+
| Properties:                           |                    |         |
+---------------------------------------+--------------------+---------+
| Distance                              | Double             | r/w     |
+---------------------------------------+--------------------+---------+
| FilterGeometryFieldName               | String             | r/w     |
+---------------------------------------+--------------------+---------+
| FilterRecordset                       | GRecordset         | r/w     |
+---------------------------------------+--------------------+---------+
| InputGeometryFieldName                | String             | r/w     |
+---------------------------------------+--------------------+---------+
| InputRecordset                        | GRecordset         | r/w     |
+---------------------------------------+--------------------+---------+
| NotOperator                           | Boolean            | r/w     |
+---------------------------------------+--------------------+---------+
| OutputRecordset                       | GRecordset         | r       |
+---------------------------------------+--------------------+---------+
| OutputStatusFieldName                 | String             | r/w     |
+---------------------------------------+--------------------+---------+
| SpatialOperator                       | Long               | r/w     |
+---------------------------------------+--------------------+---------+
