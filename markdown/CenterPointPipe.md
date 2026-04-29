# CenterPointPipe

**CenterPointPipe** is a pipe object that creates and populates a new
point geometry field by determining the logical center of the specified
input geometry. It calculates center points for geometries in an input
recordset; this will then determine locations to place labels

**Typelib:** PPipe   **ProgID:** GeoMedia.CenterPointPipe

+-----------------------------------------+--------------------+-------+
| Properties:                             |                    |       |
+-----------------------------------------+--------------------+-------+
| InputGeometryFieldName                  | String             | r/w   |
+-----------------------------------------+--------------------+-------+
| InputRecordset                          | GRecordset         | r/w   |
+-----------------------------------------+--------------------+-------+
| OutputGeometryFieldName                 | String             | r/w   |
+-----------------------------------------+--------------------+-------+
| OutputRecordset                         | GRecordset         | r     |
+-----------------------------------------+--------------------+-------+
