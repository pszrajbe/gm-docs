# RasterObject

[RasterObject]{style="font-weight: bold;"} is an item in the
DisplayedObjects collection that contains raster geometry.

[Typelib:]{style="font-weight: bold;"} PRaster     [ProgID:
]{style="font-weight: bold;"}n/a

+----------------------------------------+------------------+----------+
| Properties:                            |                  |          |
+----------------------------------------+------------------+----------+
| Bookmark                               | Variant          | r/w      |
+----------------------------------------+------------------+----------+
| GeometryFieldName                      | String           | r        |
+----------------------------------------+------------------+----------+
| Recordset                              | Object           | r/w      |
+----------------------------------------+------------------+----------+

 

+-------------------------------+----------+
| Methods:                      |          |
+-------------------------------+----------+
| GetLocatePoint                | \[out\]  |
|                               | Double   |
|                               | x,\      |
|                               | \[out\]  |
|                               | Double   |
|                               | y,\      |
|                               | \[out\]  |
|                               | Double z |
+-------------------------------+----------+
| IsEqual                       | \[in\]   |
|                               | Object   |
|                               | Object,\ |
|                               | \[out\]  |
|                               | Boolean  |
|                               | pEqual   |
+-------------------------------+----------+
| SetLocatePoint                | \[in\]   |
|                               | Double   |
|                               | x,\      |
|                               | \[in\]   |
|                               | Double   |
|                               | y,\      |
|                               | \[in\]   |
|                               | Double z |
+-------------------------------+----------+
