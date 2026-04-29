# GeometryInfo

[GeometyInfo ]{style="font-weight: bold;"}is a part of GeoMathUtilities
function library.

[Typelib: ]{style="font-weight: bold;"}PGeoMath 
[ProgID:]{style="font-weight: bold;"} n/a

+-----------------------------------+-----------------------------------+
| Methods:                          |                                   |
+-----------------------------------+-----------------------------------+
| GetComponent                      | \[in\] Object geometry,\          |
|                                   | \[in\] long ComponentIndex,\      |
|                                   | \[out, retval\] long \*result     |
+-----------------------------------+-----------------------------------+
| GetComponentCount                 | \[in\] Object geometry,\          |
|                                   | \[out, retval\] Long \*result     |
+-----------------------------------+-----------------------------------+
| GetComponentKeypointIndexOffset   | \[in\] Object geometry,\          |
|                                   | \[in\] long ComponentIndex,\      |
|                                   | \[out, retval\] long \*result     |
+-----------------------------------+-----------------------------------+
| GetKeypointCount                  | \[in\] Object geometry,\          |
|                                   | \[out, retval\] Long \*result     |
+-----------------------------------+-----------------------------------+
| GetKeypointPosition               | \[in\] Object geometry,\          |
|                                   | \[in\] long keypointIndex,\       |
|                                   | \[out, retval\] Point\*\*         |
|                                   | keypoint                          |
+-----------------------------------+-----------------------------------+
| GetKeypointType                   | \[in\] Object geometry,\          |
|                                   | \[in\] long keypointIndex,\       |
|                                   | \[out, retval\] long \*result     |
+-----------------------------------+-----------------------------------+
| GetParent                         | \[in\] IDispatch \*root,\         |
|                                   | \[in\] IDispatch \*child,\        |
|                                   | \[out, retval\] IDispatch         |
|                                   | \*\*result                        |
+-----------------------------------+-----------------------------------+
| GetRange                          | \[in\] Object geometry,\          |
|                                   | \[out\] Point loRange,\           |
|                                   | \[out\] Point hiRange             |
+-----------------------------------+-----------------------------------+
