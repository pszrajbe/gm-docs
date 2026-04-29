# GeometryObject

[GeometryObject]{style="font-weight: bold;"} is an item in the
DisplayedObjects collection that contains spatial geometry.

[Typelib:]{style="font-weight: bold;"} PView      [ProgID:
]{style="font-weight: bold;"}GeoMedia.GeometryObject

+-------------------------------------------+------------------+---+
| Properties:                               |                  |   |
+-------------------------------------------+------------------+---+
| Bookmark                                  | Variant          | r |
+-------------------------------------------+------------------+---+
| GeometryFieldName                         | String           | r |
+-------------------------------------------+------------------+---+
| Recordset                                 | Object           | r |
+-------------------------------------------+------------------+---+
| Type                                      | String           | r |
+-------------------------------------------+------------------+---+

 

+------------------------------+----------+
| Methods:                     |          |
+------------------------------+----------+
| GetLocatePoint               | \[out\]  |
|                              | Double   |
|                              | x,\      |
|                              | \[out\]  |
|                              | Double   |
|                              | y,\      |
|                              | \[out\]  |
|                              | Double z |
+------------------------------+----------+
| IsEqual                      | \[in\]   |
|                              | Object   |
|                              | Object,\ |
|                              | \[out\]  |
|                              | Boolean  |
|                              | pEqual   |
+------------------------------+----------+
| SetLocatePoint               | \[in\]   |
|                              | Double   |
|                              | x,\      |
|                              | \[in\]   |
|                              | Double   |
|                              | y,\      |
|                              | \[in\]   |
|                              | Double z |
+------------------------------+----------+
