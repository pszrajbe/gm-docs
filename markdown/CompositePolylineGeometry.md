# CompositePolylineGeometry

[CompositePolylineGeometry]{style="font-weight: bold;"} is a collection
of geometry objects. This composite geometry is similar to the
GeometryCollection object except that the geometry items in the
collection must form a single continuous linear geometry.

[Typelib: ]{style="font-weight: bold;"}PBasic  
[ProgID:]{style="font-weight: bold;"} GeoMedia.CompositePolylineGeometry

+-------------------------------------+-----------------------+---+
| Properties:                         |                       |   |
+-------------------------------------+-----------------------+---+
| Count                               | Long                  | r |
+-------------------------------------+-----------------------+---+
| Type                                | String                | r |
+-------------------------------------+-----------------------+---+

 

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
