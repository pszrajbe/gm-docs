# BasicMath

[BasicMath ]{style="font-weight: bold;"}is a part of GeoMathUtilities
function library.

[Typelib: ]{style="font-weight: bold;"}PGeoMath 
[ProgID:]{style="font-weight: bold;"} n/a

::: {align="left"}
+:-----------------------------------+:----------------+
| Methods:                           |                 |
+------------------------------------+-----------------+
| AddVectors                         | \[in\] Vector   |
|                                    | \*v1,\          |
|                                    | \[in\] Vector   |
|                                    | \*v2,\          |
|                                    | \[out, retval\] |
|                                    | Vector          |
|                                    | \*\*result      |
+------------------------------------+-----------------+
| AddVectorToPoint                   | \[in\] Vector   |
|                                    | \*v,\           |
|                                    | \[in\] Point    |
|                                    | \*p,\           |
|                                    | \[out, retval\] |
|                                    | Point           |
|                                    | \*\*result      |
+------------------------------------+-----------------+
| BuildVector                        | \[in\] Point    |
|                                    | \*p1,\          |
|                                    | \[in\] Point    |
|                                    | \*p2,\          |
|                                    | \[out, retval\] |
|                                    | Vector \*\*v    |
+------------------------------------+-----------------+
| ComputeArcBy3Points                | \[in\] Point    |
|                                    | \*start,\       |
|                                    | \[in\] Point\*  |
|                                    | arcPoint,\      |
|                                    | \[in\] Point\*  |
|                                    | end,\           |
|                                    | \[out\]         |
|                                    | Vector\*        |
|                                    | normal,\        |
|                                    | \[out\]         |
|                                    | double\*        |
|                                    | radius,\        |
|                                    | \[out\]         |
|                                    | Boolean\*       |
|                                    | greaterThanPi   |
+------------------------------------+-----------------+
| ComputeArcByOriginAndAngles        | \[in\] Point\*  |
|                                    | origin,\        |
|                                    | \[in\] Vector\* |
|                                    | normal,\        |
|                                    | \[in\] double   |
|                                    | radius,\        |
|                                    | \[in\] double   |
|                                    | startAngle,\    |
|                                    | \[in\] double   |
|                                    | sweepAngle,\    |
|                                    | \[out \]Point   |
|                                    | \*start,\       |
|                                    | \[out\] Point\* |
|                                    | end             |
+------------------------------------+-----------------+
| ComputeArcByOriginAndPoints        | \[in\] Point\*  |
|                                    | origin,\        |
|                                    | \[in\] Point    |
|                                    | \*start,\       |
|                                    | \[in\] Point\*  |
|                                    | end,\           |
|                                    | \[in\] Vector\* |
|                                    | normal,\        |
|                                    | \[out\]         |
|                                    | double\*        |
|                                    | radius,\        |
|                                    | \[out\] Boolean |
|                                    | \*              |
|                                    | greaterThanPi   |
+------------------------------------+-----------------+
| CrossProduct                       | \[in\] Vector   |
|                                    | \*v1,\          |
|                                    | \[in\] Vector   |
|                                    | \*v2,\          |
|                                    | \[out, retval\] |
|                                    | Vector          |
|                                    | \*\*result      |
+------------------------------------+-----------------+
| DotProduct                         | \[in\] Vector   |
|                                    | \*v1,\          |
|                                    | \[in\] Vector   |
|                                    | \*v2,\          |
|                                    | \[out, retval\] |
|                                    | double \*result |
+------------------------------------+-----------------+
| ExtractGeometry                    | \[in\] Point    |
|                                    | StartPoint,\    |
|                                    | \[in\] Point    |
|                                    | EndPoint,\      |
|                                    | \[in\] Boolean  |
|                                    | ReversePoints,\ |
|                                    | \[in\] Object   |
|                                    | InputGeometry,\ |
|                                    | \[out\] Object  |
|                                    | OutputGeometry  |
+------------------------------------+-----------------+
| GetArcChordInfo                    | \[in\] Point    |
|                                    | \*start,\       |
|                                    | \[in\] Point\*  |
|                                    | end,\           |
|                                    | \[in\] Vector\* |
|                                    | normal,\        |
|                                    | \[in\] Boolean  |
|                                    | greaterThanPi,\ |
|                                    | \[out\] double  |
|                                    | \*halfChord,\   |
|                                    | \[out\] Point   |
|                                    | \*chordMiddle,\ |
|                                    | \[out\]         |
|                                    | Vector\*        |
|                                    | bisector        |
+------------------------------------+-----------------+
| GetArcMidPoint                     | \[in\] double   |
|                                    | radius,\        |
|                                    | \[in\] Boolean  |
|                                    | greaterThanPi,\ |
|                                    | \[in\] double   |
|                                    | halfChord,\     |
|                                    | \[in\] Point\*  |
|                                    | chordMiddle,\   |
|                                    | \[in\] Vector\* |
|                                    | bisector,\      |
|                                    | \[out, retval\] |
|                                    | Point           |
|                                    | \*\*result      |
+------------------------------------+-----------------+
| GetArcOrigin                       | \[in\] double   |
|                                    | radius,\        |
|                                    | \[in\] double   |
|                                    | halfChord,\     |
|                                    | \[in\] Point\*  |
|                                    | chordMiddle,\   |
|                                    | \[in\] Vector\* |
|                                    | bisector,\      |
|                                    | \[out, retval\] |
|                                    | Point           |
|                                    | \*\*result      |
+------------------------------------+-----------------+
| GetXAxis                           | \[out, retval\] |
|                                    | Vector          |
|                                    | \*\*xAxis       |
+------------------------------------+-----------------+
| GetYAxis                           | \[out, retval\] |
|                                    | Vector          |
|                                    | \*\*yAxis       |
+------------------------------------+-----------------+
| GetZAxis                           | \[out, retval\] |
|                                    | Vector          |
|                                    | \*\*zAxis       |
+------------------------------------+-----------------+
| InvertMatrix                       | \[in\] Matrix   |
|                                    | \*inMatrix,\    |
|                                    | \[out, retval\] |
|                                    | Matrix          |
|                                    | \*\*outMatrix   |
+------------------------------------+-----------------+
| Magnitude                          | \[in\]Vector    |
|                                    | \*v,\           |
|                                    | \[out, retval\] |
|                                    | Double \*result |
+------------------------------------+-----------------+
| MultiplyMatrices                   | \[in\] Matrix   |
|                                    | \*matrix1,\     |
|                                    | \[in\] Matrix   |
|                                    | \*matrix2,\     |
|                                    | \[out, retval\] |
|                                    | Matrix          |
|                                    | \*\*result      |
+------------------------------------+-----------------+
| Normalize                          | \[in\] Vector   |
|                                    | \*v,\           |
|                                    | \[out, retval\] |
|                                    | Vector          |
|                                    | \*\*result      |
+------------------------------------+-----------------+
| PointIsWithinArc                   | \[in\] Point    |
|                                    | \*start,\       |
|                                    | \[in\] Point\*  |
|                                    | end,\           |
|                                    | \[in\] Vector\* |
|                                    | normal,\        |
|                                    | \[in\] Point\*  |
|                                    | arcpoint,\      |
|                                    | \[out, retval\] |
|                                    | Boolean         |
|                                    | \*result        |
+------------------------------------+-----------------+
| ScaleVector                        | \[in\] Vector   |
|                                    | \*v,\           |
|                                    | \[in\] Double   |
|                                    | scale,\         |
|                                    | \[out, retval\] |
|                                    | Vector          |
|                                    | \*\*result      |
+------------------------------------+-----------------+
| SetMatrixToIdentity                | \[in\]Matrix    |
|                                    | \*matrix        |
+------------------------------------+-----------------+
| StrokeGeometry                     | \[in\] Object   |
|                                    | InputGeometry\  |
|                                    | \[out\] Object  |
|                                    | StrokedGeometry |
+------------------------------------+-----------------+
| SubtractVectors                    | \[in\] Vector   |
|                                    | \*v1,\          |
|                                    | \[in\] Vector   |
|                                    | \*v2,\          |
|                                    | \[out, retval\] |
|                                    | Vector          |
|                                    | \*\*result      |
+------------------------------------+-----------------+
| TransformPointByMatrix             | \[in\] Matrix   |
|                                    | \*matrix,\      |
|                                    | \[in\] Point    |
|                                    | \*inPoint,\     |
|                                    | \[out, retval\] |
|                                    | Point           |
|                                    | \*\*outPoint    |
+------------------------------------+-----------------+
| TransformVectorByMatrix            | \[in\] Point\*  |
|                                    | origin,\        |
|                                    | \[in\] Vector\* |
|                                    | normal,\        |
|                                    | \[in\] double   |
|                                    | radius,\        |
|                                    | \[in\] double   |
|                                    | startAngle,\    |
|                                    | \[in\] double   |
|                                    | sweepAngle,\    |
|                                    | \[out\] Point   |
|                                    | \*start,\       |
|                                    | \[out\] Point\* |
|                                    | end             |
+------------------------------------+-----------------+
:::
