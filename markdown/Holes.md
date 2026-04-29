# Holes

[Holes]{style="font-weight: bold;"} is a heterogeneous collection of
shape geometries. This collection may

include RectangleGeometry, PolygonGeometry, or CompositePolygonGeometry

objects. The type of this object is GeometryCollection.

[Typelib: ]{style="font-weight: bold;"}PBasic  
[ProgID:]{style="font-weight: bold;"} GeoMedia.GeometryCollection

+------------------------------------+-----------------------+---+
| Properties:                        |                       |   |
+------------------------------------+-----------------------+---+
| Count                              | Long                  | r |
+------------------------------------+-----------------------+---+
| Type                               | String                | r |
+------------------------------------+-----------------------+---+

 

+---------------------+-----------------+
| Methods:            |                 |
+---------------------+-----------------+
| Add                 | \[in\] Object   |
|                     | geometry,\      |
|                     | \[in,optional\] |
|                     | Variant vIndex  |
+---------------------+-----------------+
| Item                | \[in\] Variant  |
|                     | vIndex          |
+---------------------+-----------------+
| Remove              | \[in\] Variant  |
|                     | vIndex          |
+---------------------+-----------------+
