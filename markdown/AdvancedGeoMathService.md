# AdvGeoMathService

The **GeoMathService** and **AdvGeoMathService** objects provide
interfaces to the GeoMath and Advanced GeoMath libraries, respectively,
that are callable from the .NET CLR.

**Typelib:** AdvGeoMath  **ProgID:** n/a

  ---------------------------------- -------- -----
  Properties:                                  
  DegreestoRadiansConversionFactor   Double   r
  PI                                 Double   r
  PIOver2                            Double   r
  PIOver3                            Double   r
  PIOver4                            Double   r
  PITimes2                           Double   r
  PositionalTolerance                Double   r/w
  RadiansToDegreesConversionFactor   Double   r
  Squared PositionalTolerance        Double   r
  XAxis                              Vector   r
  YAxis                              Vector   r
  ZAxis                              Vector   r
  ---------------------------------- -------- -----

 

+:---------------------------------------+:----------------------------------+
| [Methods:]{style="font-weight: bold;"} |                                   |
+----------------------------------------+-----------------------------------+
| AddVectors                             | \[in\] Vector \*v1,\              |
|                                        | \[in\] Vector \*v2,\              |
|                                        | \[out,retval\] Vector \*\*result  |
+----------------------------------------+-----------------------------------+
| AddVectorToPoint                       | \[in\] Vector \*v,\               |
|                                        | \[in\] Point \*p,\                |
|                                        | \[out,retval\] Point \*\*result   |
+----------------------------------------+-----------------------------------+
| ArcIntersectArc                        | \[in\] ArcGeometry \*Arc1,\       |
|                                        | \[in\] ArcGeometry \*Arc2,\       |
|                                        | \[out\] Point                     |
|                                        | \*\*IntersectionPoint1,\          |
|                                        | \[out\] Point                     |
|                                        | \*\*IntersectionPoint2,\          |
|                                        | \[out\] IntersectionTypeEnum      |
|                                        | \*IntersectionType                |
+----------------------------------------+-----------------------------------+
| BreakLinearGeometryWithPoint           | \[in\] IDispatch                  |
|                                        | \*InputGeometry,\                 |
|                                        | \[in\] Point \*breakPoint,\       |
|                                        | \[out\] IDispatch \*outputGeom1,\ |
|                                        | \[out\] IDispatch \*outputGeom2   |
+----------------------------------------+-----------------------------------+
| BreakPolygonGeometryWithLinear         | \[in\] IDispatch                  |
|                                        | \*polygonGeometry,\               |
|                                        | \[in\] IDispatch                  |
|                                        | \*linearGeometry,\                |
|                                        | \[out\] IDispatch \*outputGeom1,\ |
|                                        | \[out\] IDispatch \*outputGeom2   |
+----------------------------------------+-----------------------------------+
| BuildVector                            | \[in\] Point \*point1,\           |
|                                        | \[in\] Point \*point2,\           |
|                                        | \[out,retval\] Vector \*\*v       |
+----------------------------------------+-----------------------------------+
| ChangeHeight                           | \[in\] IDispatch                  |
|                                        | \*InputGeometry,\                 |
|                                        | \[in\] Double NewHeight           |
+----------------------------------------+-----------------------------------+
| CompressGeometry                       | \[in,out\] IDispatch              |
|                                        | \*\*ppGeometry,\                  |
|                                        | \[out\] VARIANT_BOOL \*pbModified |
+----------------------------------------+-----------------------------------+
| ComputeArcBy3Points                    | \[in\] Point \*start,\            |
|                                        | \[in\] Point \*arcPoint,\         |
|                                        | \[in\] Point \*end,\              |
|                                        | \[in\] Vector normal,\            |
|                                        | \[out\] Double radius,\           |
|                                        | \[out,retval\] VARIANT_BOOL       |
|                                        | greaterThanPi                     |
+----------------------------------------+-----------------------------------+
| ComputeArcByOriginAndAngles            | in\] Point \*origin,\             |
|                                        | \[in\] Vector \*normal,\          |
|                                        | \[in\] Double radius,\            |
|                                        | \[in\] Double startAngle,\        |
|                                        | \[in\] Double sweepAngle\         |
|                                        | \[in\] Point \*start,\            |
|                                        | \[in\] Point \*end                |
+----------------------------------------+-----------------------------------+
| ComputeArcByOriginAndPoints            | \[in\] Point \*origin,\           |
|                                        | \[in\] Point \*start,\            |
|                                        | \[in\] Point \*end,\              |
|                                        | \[in\] Vector normal,\            |
|                                        | out\] Double radius,\             |
|                                        | \[out,retval\] VARIANT_BOOL       |
|                                        | greaterThanPi                     |
+----------------------------------------+-----------------------------------+
| CopyGeometry                           | \[in\] IDispatch \*original,\     |
|                                        | \[retval, out\] IDispatch         |
|                                        | \*\*copy                          |
+----------------------------------------+-----------------------------------+
| CopyGeometryParallel                   | \[in\] IDispatch                  |
|                                        | \*InputGeometry,\                 |
|                                        | \[in\] Double OffsetDistance,\    |
|                                        | \[out\] IDispatch                 |
|                                        | \*RightGeomety,\                  |
|                                        | \[out\] IDispatch \*LeftGeomety,\ |
|                                        | \[out,retval\] VARIANT_BOOL       |
|                                        | \*Created                         |
+----------------------------------------+-----------------------------------+
| CreateFillet                           | \[in\] Point \*Line1Point1,\      |
|                                        | \[in\] Point \*Line1Point2,\      |
|                                        | \[in\] Point \*Line2Point1,\      |
|                                        | \[in\] Point \*Line2Point2,\      |
|                                        | \[in\] Point \*InputPoint,\       |
|                                        | \[in\] Point \*CenterPoint,\      |
|                                        | \[in\] Point \*TangentPoint1,\    |
|                                        | \[in\] Point \*TangentPoint2,\    |
|                                        | \[out,retval\] VARIANT_BOOL       |
|                                        | \*Created                         |
+----------------------------------------+-----------------------------------+
| CreateOffsetGeometries                 | \[in\] IDispatch                  |
|                                        | \*InputGeometry,\                 |
|                                        | \[in\] Point \*InputPoint,\       |
|                                        | \[in\] Double OffsetDistance,\    |
|                                        | \[out\] IDispatch                 |
|                                        | \*OffsetGeomety,\                 |
|                                        | \[out,retval\] VARIANT_BOOL       |
|                                        | \*Created                         |
+----------------------------------------+-----------------------------------+
| CrossProduct                           | \[in\] Vector \*v1,\              |
|                                        | \[in\] Vector \*v2,\              |
|                                        | \[out,retval\] Double \*\*result  |
+----------------------------------------+-----------------------------------+
| DotProduct                             | \[in\] Vector \*v1,\              |
|                                        | \[in\] Vector \*v2,\              |
|                                        | \[out,retval\] Double \*result    |
+----------------------------------------+-----------------------------------+
| ExtendedSegmentIntersectArc            | \[in\] Point \*ES1V1,\            |
|                                        | \[in\] Point \*ES1V2,\            |
|                                        | \[in\] ArcGeometry \*Arc,\        |
|                                        | \[out\] Point                     |
|                                        | \*\*IntersectionPoint1,\          |
|                                        | \[out\] IntersectionTypeEnum      |
|                                        | \*IntersectionType1\              |
|                                        | \[out\] Point                     |
|                                        | \*\*IntersectionPoint2,\          |
|                                        | \[out\] IntersectionTypeEnum      |
|                                        | \*IntersectionType2               |
+----------------------------------------+-----------------------------------+
| ExtendedSegmentIntersectSegment        | \[in\] Point \*ES1V1,\            |
|                                        | \[in\] Point \*ES1V2,\            |
|                                        | \[in\] Point \*S2V1,\             |
|                                        | \[in\] Point \*S2V2,\             |
|                                        | \[out\] Point                     |
|                                        | \*\*IntersectionPoint,\           |
|                                        | \[out\] IntersectionTypeEnum      |
|                                        | \*IntersectionType                |
+----------------------------------------+-----------------------------------+
| ExtendToGeometries                     | \[in\] IDispatch                  |
|                                        | \*InputGeometry,\                 |
|                                        | \[in\] Point \*InputPoint,\       |
|                                        | \[in\] IDispatch                  |
|                                        | \*TargetGeometries,\              |
|                                        | \[out\] IDispatch \*NewGeomety,\  |
|                                        | \[out\] IDispatch                 |
|                                        | \*ExtendedGeomety,\               |
|                                        | \[out, optional\] Variant         |
|                                        | AppendSegment,\                   |
|                                        | \[out,retval\] VARIANT_BOOL       |
|                                        | \*Extended                        |
+----------------------------------------+-----------------------------------+
| ExtractGeometry                        | \[in\] Point \*StartPt,\          |
|                                        | \[in\] Point \*EndPt,\            |
|                                        | \[in\] VARIANT_BOOL b             |
|                                        | ReversePoints,\                   |
|                                        | \[in\] IDispatch \*               |
|                                        | InputGeometry,\                   |
|                                        | \[out\] IDispatch \*\*            |
|                                        | OutputGeometry                    |
+----------------------------------------+-----------------------------------+
| FilterPolylineByDistance               | \[in\] Points \*polyline,\        |
|                                        | \[in\] Double filter_value        |
+----------------------------------------+-----------------------------------+
| FilterPolylineByDP                     | \[in\] Points \*polyline,\        |
|                                        | \[in\] Double filter_value        |
+----------------------------------------+-----------------------------------+
| GetArchChordInfo                       | \[in\] Point \*start,\            |
|                                        | \[in\] Point \*end,\              |
|                                        | \[in\] Vector \*normal,\          |
|                                        | \[in\] VARIANT_BOOL               |
|                                        | greaterThanPi,\                   |
|                                        | \[out\] Double \*halfChord,\      |
|                                        | \[in\] Point \*chordMiddle,\      |
|                                        | \[in\] Vector \*bisector          |
+----------------------------------------+-----------------------------------+
| GetArcMidPoint                         | \[in\] Double radius,\            |
|                                        | \[in\] VARIANT_BOOL               |
|                                        | greaterThanPi,\                   |
|                                        | \[in\] Double halfChord,\         |
|                                        | \[in\] Point \*chordMiddle,\      |
|                                        | \[in\] Vector \*bisector,\        |
|                                        | \[in\] Vector normal,\            |
|                                        | \[out,retval\] Point \*\*result   |
+----------------------------------------+-----------------------------------+
| GetArcOrigin                           | \[in\] Double radius,\            |
|                                        | \[in\] Double halfChord,\         |
|                                        | \[in\] Point \*chordMiddle,\      |
|                                        | \[in\] Vector \*bisector,\        |
|                                        | \[in\] Vector normal,\            |
|                                        | \[in\] Point \*chordMiddle,\      |
|                                        | \[out,retval\] Point \*\*result   |
+----------------------------------------+-----------------------------------+
| GetArcSweepAngle                       | \[in\] Point \*StartPoint,\       |
|                                        | \[in\] Point \*EndPoint,\         |
|                                        | \[in\] Point \*OriginPoint,\      |
|                                        | \[in\] Vector \*Normal,\          |
|                                        | \[out\] Double \*sweepAngle       |
+----------------------------------------+-----------------------------------+
| GetComponent                           | \[in\] GeometryCollection         |
|                                        | \*geometry,\                      |
|                                        | \[in\] Long componentIndex,\      |
|                                        | \[out,retval\] IDispatch          |
|                                        | \*\*result                        |
+----------------------------------------+-----------------------------------+
| GetComponentCount                      | \[in\] GeometryCollection         |
|                                        | \*geometry,\                      |
|                                        | \[out,retval\] Long \*result      |
+----------------------------------------+-----------------------------------+
| GetComponentKeypointIndex              | \[in\] IDispatch \*geometry,\     |
|                                        | \[in\] Long componentIndex,\      |
|                                        | \[out,retval\] Long \*\*result    |
+----------------------------------------+-----------------------------------+
| GetGraphicTextBox                      | \[in\] IDispatch \*pGeometry,\    |
|                                        | \[in\] Double MapScale,\          |
|                                        | \[in\] BSTR FontName,\            |
|                                        | \[in\] Long FontSize,\            |
|                                        | \[in\] VARIANT_BOOL FontBold,\    |
|                                        | \[in\] VARIANT_BOOL FontItalic,\  |
|                                        | \[in\] VARIANT_BOOL               |
|                                        | FontUnderline,\                   |
|                                        | \[in\] CoordSystem                |
|                                        | \*pCoordSystem,\                  |
|                                        | \[out,retval\] IDispatch          |
|                                        | \*\*ppvValue                      |
+----------------------------------------+-----------------------------------+
| GetKeypointCount                       | \[in\] IDispatch \*geometry,\     |
|                                        | \[out,retval\] Long \*result      |
+----------------------------------------+-----------------------------------+
| GetKeypointPosition                    | \[in\] IDispatch \*geometry,\     |
|                                        | \[in\] Long keypointIndex,\       |
|                                        | \[out,retval\] Point \*\*keypoint |
+----------------------------------------+-----------------------------------+
| GetKeypointType                        | \[in\] IDispatch \*geometry,\     |
|                                        | \[in\] Long keypointIndex,\       |
|                                        | \[out,retval\]                    |
|                                        | PBasic.KeypointConstants \*result |
+----------------------------------------+-----------------------------------+
| GetParent                              | \[in\] IDispatch \*root,\         |
|                                        | \[in\] IDispatch \*child,\        |
|                                        | \[out,retval\] IDispatch          |
|                                        | \*\*result                        |
+----------------------------------------+-----------------------------------+
| GetRange                               | \[in\] IDispatch \*geometry,\     |
|                                        | \[in\] Point loRange,\            |
|                                        | \[in\] Point hiRange              |
+----------------------------------------+-----------------------------------+
| InvertMatrix                           | \[in\] Matrix \*InMatrix\         |
|                                        | \[out\] Matrix \*\*outMatrix      |
+----------------------------------------+-----------------------------------+
| Magnitude                              | \[in\] Vector \*v\                |
|                                        | \[out,retval\] Double \*result    |
+----------------------------------------+-----------------------------------+
| MoveGeometry                           | \[in\] IDispatch \*original,\     |
|                                        | \[in\] Vector \*delta             |
+----------------------------------------+-----------------------------------+
| MultiplyMatrices                       | \[in\] Matrix \*matrix1\          |
|                                        | \[in\] Matrix \*matrix2\          |
|                                        | \[out\] Matrix \*\*result         |
+----------------------------------------+-----------------------------------+
| Normalize                              | \[in\] Vector \*v,\               |
|                                        | \[out,retval\] Vector \*\*result  |
+----------------------------------------+-----------------------------------+
| PointInPolygon                         | \[in\] Point \*InputPoint,\       |
|                                        | \[in\] Points \*polygon,\         |
|                                        | \[retval, out\] InsidePolygonEnum |
|                                        | \*insidePolygon                   |
+----------------------------------------+-----------------------------------+
| PointIsWithinArc                       | \[in\] Point start,\              |
|                                        | \[in\] Point end,\                |
|                                        | \[in\] Vector normal,\            |
|                                        | \[in\] Point testPoint,\          |
|                                        | \[out,retval\] VARIANT_BOOL       |
|                                        | result                            |
+----------------------------------------+-----------------------------------+
| PointOnSegment                         | \[in\] Point \*StartPoint,\       |
|                                        | \[in\] Point \*EndPoint,\         |
|                                        | \[in\] Point \*pt,\               |
|                                        | \[out,retval\] VARIANT_BOOL       |
|                                        | \*onSegment                       |
+----------------------------------------+-----------------------------------+
| PointsAreEqual                         | \[in\] Point \*point1,\           |
|                                        | \[in\] Point \*point2,\           |
|                                        | \[out,retval\] VARIANT_BOOL       |
|                                        | \*isEqual                         |
+----------------------------------------+-----------------------------------+
| ProjectPointOnLineAtAngle              | \[in\] Point \*StartPt,\          |
|                                        | \[in\] Point \*EndPt,\            |
|                                        | \[in\] Point \*AnchorPt,\         |
|                                        | \[in\] Point \*ReferencePt,\      |
|                                        | \[in\] Double angle,\             |
|                                        | \[out,retval\] Point              |
|                                        | \*\*ProjectedPoint                |
+----------------------------------------+-----------------------------------+
| ProjectPointToSegment                  | \[in\] Point \*StartPoint,\       |
|                                        | \[in\] Point \*EndPoint,\         |
|                                        | \[in\] Point \*pt,\               |
|                                        | \[retval, out\] Point             |
|                                        | \*\*SnapPoint                     |
+----------------------------------------+-----------------------------------+
| ReverseGeometry                        | \[in\] IDispatch \*In Geometry,\  |
|                                        | \[out,retval\] IDispatch \*Out    |
|                                        | Geometry                          |
+----------------------------------------+-----------------------------------+
| RotateGeometry                         | \[in,out\] IDispatch              |
|                                        | \*\*original,\                    |
|                                        | \[in\] Point \*AnchorPoint,\      |
|                                        | \[in\] Double RotateAngle         |
+----------------------------------------+-----------------------------------+
| ScaleVector                            | in\] Vector \*v,\                 |
|                                        | \[in\] Double scale,\             |
|                                        | \[out,retval\] Vector \*\*result  |
+----------------------------------------+-----------------------------------+
| SegmentIntersectArc                    | \[in\] Point \*S1V1,\             |
|                                        | \[in\] Point \*S1V2,\             |
|                                        | \[in\] ArcGeometry \*Arc,\        |
|                                        | \[out\] Point                     |
|                                        | \*\*IntersectionPoint1,\          |
|                                        | \[out\] Point                     |
|                                        | \*\*IntersectionPoint2,\          |
|                                        | \[out\] IntersectionTypeEnum      |
|                                        | \*IntersectionType                |
+----------------------------------------+-----------------------------------+
| SegmentIntersectSegment                | \[in\] Point \*S1V1,\             |
|                                        | \[in\] Point \*S1V2,\             |
|                                        | \[in\] Point \*S2V1,\             |
|                                        | \[in\] Point \*S2V2,\             |
|                                        | \[out\] Point                     |
|                                        | \*\*IntersectionPoint,\           |
|                                        | \[out\] IntersectionTypeEnum      |
|                                        | \*IntersectionType                |
+----------------------------------------+-----------------------------------+
| SetMatrixToIdentity                    | \[in\] Matrix \*matrix            |
+----------------------------------------+-----------------------------------+
| StrokeGeometry                         | \[in\] IDispatch \*               |
|                                        | InputGeometry\                    |
|                                        | \[out\] IDispatch \*\*            |
|                                        | StrokedGeometry                   |
+----------------------------------------+-----------------------------------+
| SubtractVectors                        | \[in\] Vector \*v1,\              |
|                                        | \[in\] Vector \*v2,\              |
|                                        | \[out,retval\] Vector \*\*result  |
+----------------------------------------+-----------------------------------+
| TransformGeometry                      | \[in\] IDispatch \*original,\     |
|                                        | \[in\] Matrix \*transformation    |
+----------------------------------------+-----------------------------------+
| TransformPointByMatrix                 | \[in\] Matrix \*matrix\           |
|                                        | \[in\] Point \*inPoint\           |
|                                        | \[out,retval\] Point \*\*outPoint |
+----------------------------------------+-----------------------------------+
| TransformVectorByMatrix                | \[in\] Matrix \*matrix\           |
|                                        | \[in\] Vector \*vector\           |
|                                        | \[out,retval\] Vector \*\*result  |
+----------------------------------------+-----------------------------------+
| TrimToGeometries                       | \[in\] IDispatch                  |
|                                        | \*InputGeometry,\                 |
|                                        | \[in\] Point \*InputPoint,\       |
|                                        | \[in\] IDispatch                  |
|                                        | \*CrossingGeometries,\            |
|                                        | \[out\] IDispatch \*NewGeomety,\  |
|                                        | \[out\] IDispatch                 |
|                                        | \*TrimmedGeomety,\                |
|                                        | \[out,retval\] VARIANT_BOOL       |
|                                        | \*trimmed                         |
+----------------------------------------+-----------------------------------+
| VectorIsNull                           | \[in\] Vector \*vector\           |
|                                        | \[out,retval\] VARIANT_BOOL       |
|                                        | \*isNull                          |
+----------------------------------------+-----------------------------------+

 
