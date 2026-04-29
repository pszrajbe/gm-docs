# GeometryDigitizeService

[GeometryDigitizeService]{style="font-weight: bold;"} supports the
viewing of geometry objects that are not currently stored in the
database (during creation or for temporary objects).

[Typelib:]{style="font-weight: bold;"} PClient     [ProgID:
]{style="font-weight: bold;"}GeoMedia.GeometryDigitizeService

+-------------------------------------+-------------------+------------+
| Properties:                         |                   |            |
+-------------------------------------+-------------------+------------+
| GeometryCount                       | Long              | r          |
+-------------------------------------+-------------------+------------+
| MapView                             | Object            | r/w        |
+-------------------------------------+-------------------+------------+

 

+---------------------+---------------------------------------+
| Methods:            |                                       |
+---------------------+---------------------------------------+
| AddMapView          | \[in\] Object MapView                 |
+---------------------+---------------------------------------+
| AppendGeometry      | \[in\] Object geometry,\              |
|                     | \[in\] Object geometryStyle,\         |
|                     | \[optional, in\] Variant keyPtStyle,\ |
|                     | \[retval, out\] Long index            |
+---------------------+---------------------------------------+
| AppendPoint         | \[in\] Object point,\                 |
|                     | \[optional, in\] Variant item         |
+---------------------+---------------------------------------+
| DynamicPoint        | \[in\] Object point,\                 |
|                     | \[optional, in\] Variant item         |
+---------------------+---------------------------------------+
| ExtendGeometry      | \[in\] Object Item,\                  |
|                     | \[in\] IDispatch newGeometry,\        |
|                     | \[in\] Variant isEmpty                |
+---------------------+---------------------------------------+
| GetDigitizeMode     | \[in\] Object Item                    |
+---------------------+---------------------------------------+
| GetGeometry         | \[in\] Long index,\                   |
|                     | \[out, retval\] Object geometry       |
+---------------------+---------------------------------------+
| IsGeometryComplete  | \[optional, in\]Variant item,\        |
|                     | \[retval, out\] Boolean isValid       |
+---------------------+---------------------------------------+
| IsGeometryValid     | \[optional, in\] Variant item,\       |
|                     | \[retval, out\] Boolean isValid       |
+---------------------+---------------------------------------+
| RemoveAllGeometries |                                       |
+---------------------+---------------------------------------+
| RemoveAllPoints     | \[optional, in\] Variant item         |
+---------------------+---------------------------------------+
| RemoveGeometry      | \[in\] Variant item                   |
+---------------------+---------------------------------------+
| RemoveLastGeometry  | \[in\] Object Item                    |
+---------------------+---------------------------------------+
| RemoveLastPoint     | \[optional, in\] Variant item         |
+---------------------+---------------------------------------+
| RemoveMapView       | \[in\] Object MapView                 |
+---------------------+---------------------------------------+
| SetDigitizeMode     | \[in\] Object Item\                   |
|                     | \[in\] Integer Mode                   |
+---------------------+---------------------------------------+
