# GeometryMath

[GeometryMath ]{style="font-weight: bold;"}is a part of the
GeoMathUtilities function library.

[Typelib: ]{style="font-weight: bold;"}PGeoMath 
[ProgID:]{style="font-weight: bold;"} n/a

+----------------------------------------+-----------------------------------+
| [Methods:]{style="font-weight: bold;"} |                                   |
+----------------------------------------+-----------------------------------+
| CopyGeometry                           | \[in\] IDispatch \*original,\     |
|                                        | \[retval, out\] IDispatch         |
|                                        | \*\*copy                          |
+----------------------------------------+-----------------------------------+
| MoveGeometry                           | \[in\] IDispatch \*original,\     |
|                                        | \[in\] Vector \*delta             |
+----------------------------------------+-----------------------------------+
| PointInPolygon                         | \[in\] Point \*pInputPoint,\      |
|                                        | \[in\] Points \*pPolygon,\        |
|                                        | \[retval, out\] Long              |
|                                        | \*insidePolygon                   |
+----------------------------------------+-----------------------------------+
| PointOnSegment                         | \[in\] Point \*StartPoint,\       |
|                                        | \[in\] Point \*EndPoint,\         |
|                                        | \[in\] Point \*pt,\               |
|                                        | \[retval, out\] Boolean           |
|                                        | \*onSegment                       |
+----------------------------------------+-----------------------------------+
| ProjectPointToSegment                  | \[in\] Point \*StartPoint,\       |
|                                        | \[in\] Point \*EndPoint,\         |
|                                        | \[in\] Point \*pt,\               |
|                                        | \[retval, out\] Point             |
|                                        | \*\*SnapPoint                     |
+----------------------------------------+-----------------------------------+
| ReverseGeoMetry                        | \[in\] Geometry Geometry          |
+----------------------------------------+-----------------------------------+
| RotateGeometry                         | \[in/out\] Geometry Geometry,\    |
|                                        | \[in\] Point BasePoint,\          |
|                                        | \[in\] Double RotationAngle       |
+----------------------------------------+-----------------------------------+
| TransformGeometry                      | \[in\] IDispatch \*original,\     |
|                                        | \[in\] Matrix \*transformation    |
+----------------------------------------+-----------------------------------+
