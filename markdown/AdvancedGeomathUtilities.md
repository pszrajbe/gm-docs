# AdvancedGeoMathUtilities

[AdvancedGeoMathUtilities]{style="font-weight: bold;"} are a set of
utilities that retrieve information about the geometry objects. They
consist of GeometryFilters, AdvGeometryMath and GeometryValidation. This
library is only available from VB.

[Typelib:]{style="font-weight: bold;"} PAdvGMth   [ProgID:
]{style="font-weight: bold;"}n/a

+--------------------------------+-------------------------------------+
| Methods:                       |                                     |
+--------------------------------+-------------------------------------+
| BreakLinearGeometryWithPoint   | \[in\] IDispatch \*InputGeometry,\  |
|                                | \[in\] Point \*breakPoint,\         |
|                                | \[out\] IDispatch \*outputGeom1,\   |
|                                | \[out\] IDispatch \*outputGeom2     |
+--------------------------------+-------------------------------------+
| BreakPolygonGeometryWithLinear | \[in\] IDispatch                    |
|                                | \*polygonGeometry,\                 |
|                                | \[in\] IDispatch \*linearGeometry,\ |
|                                | \[out\] IDispatch \*outputGeom1,\   |
|                                | \[out\] IDispatch \*outputGeom2     |
+--------------------------------+-------------------------------------+
| ChangeHeight                   | \[in\] IDispatch \*InputGeometry,\  |
|                                | \[in\] Double NewHeight             |
+--------------------------------+-------------------------------------+
| CopyGeometryParallel           | \[in\] IDispatch \*InputGeometry,\  |
|                                | \[in\] Double OffsetDistance,\      |
|                                | \[out\] IDispatch \*RightGeomety,\  |
|                                | \[out\] IDispatch \*LeftGeomety,\   |
|                                | \[out,retval\] VARIANT_BOOL         |
|                                | \*Created                           |
+--------------------------------+-------------------------------------+
| CreateOffsetGeometries         | \[in\] IDispatch \*InputGeometry,\  |
|                                | \[in\] Point \*InputPoint,\         |
|                                | \[in\] Double OffsetDistance,\      |
|                                | \[out\] IDispatch \*OffsetGeomety,\ |
|                                | \[out,retval\] VARIANT_BOOL         |
|                                | \*Created                           |
+--------------------------------+-------------------------------------+
| ExtendToGeometries             | \[in\] IDispatch \*InputGeometry,\  |
|                                | \[in\] Point \*InputPoint,\         |
|                                | \[in\] IDispatch                    |
|                                | \*TargetGeometries,\                |
|                                | \[out\] IDispatch \*NewGeomety,\    |
|                                | \[out\] IDispatch                   |
|                                | \*ExtendedGeomety,\                 |
|                                | \[out, optional\] Variant           |
|                                | AppendSegment,\                     |
|                                | \[out,retval\] VARIANT_BOOL         |
|                                | \*Extended                          |
+--------------------------------+-------------------------------------+
| FilterPolylineByDistance       | \[in\] Points \*polyline,\          |
|                                | \[in\] Double filter_value          |
+--------------------------------+-------------------------------------+
| FilterPolylineByDP             | \[in\] Points \*polyline,\          |
|                                | \[in\] Double filter_value          |
+--------------------------------+-------------------------------------+
| HoleIntersectHole              | \[in\] Points \*pHole1,\            |
|                                | \[in\] Points \*pHole2,\            |
|                                | \[out,retval\] VARIANT_BOOL         |
|                                | \*intersects                        |
+--------------------------------+-------------------------------------+
| KickBack                       | \[in\] Points \*pPoints,\           |
|                                | \[out\] GeometryCollection          |
|                                | \*\*ppAnomalies\                    |
|                                | \[out,retval\] VARIANT_BOOL         |
|                                | \*kickbacks                         |
+--------------------------------+-------------------------------------+
| LineIntersectLine              | \[in\] Point \*pL1V1,\              |
|                                | \[in\] Point \*pL1V2,\              |
|                                | \[in\] Point \*pL2V1,\              |
|                                | \[in\] Point \*pL2V2,\              |
|                                | \[in\] Point \*InputPoint,\         |
|                                | \[out\] Double \*T\                 |
|                                | \[out\] Long \*intersectiontype     |
+--------------------------------+-------------------------------------+
| LoopsInPolygon                 | \[in\] Points \*pPoints,\           |
|                                | \[out\] GeometryCollection          |
|                                | \*\*ppAnomalies\                    |
|                                | \[out,retval\] VARIANT_BOOL \*loops |
+--------------------------------+-------------------------------------+
| ProjectPointOnLineAtAngle      | \[in\] Point \*StartPt,\            |
|                                | \[in\] Point \*EndPt,\              |
|                                | \[in\] Point \*AnchorPt,\           |
|                                | \[in\] Point \*ReferencePt,\        |
|                                | \[in\] Double angle,\               |
|                                | \[out,retval\] Point                |
|                                | \*\*ProjectedPoint                  |
+--------------------------------+-------------------------------------+
| TrimToGeometries               | \[in\] IDispatch \*InputGeometry,\  |
|                                | \[in\] Point \*InputPoint,\         |
|                                | \[in\] IDispatch                    |
|                                | \*CrossingGeometries,\              |
|                                | \[out\] IDispatch \*NewGeomety,\    |
|                                | \[out\] IDispatch                   |
|                                | \*TrimmedGeomety,\                  |
|                                | \[out,retval\] VARIANT_BOOL         |
|                                | \*trimmed                           |
+--------------------------------+-------------------------------------+
