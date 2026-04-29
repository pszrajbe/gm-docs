# AdvancedSnapService

The[ AdvancedSnapService]{style="font-weight: bold;"} object provides
automation for projecting an input point to an input geometry within a
given input tolerance.

[Typelib:]{style="font-weight: bold;"} GMAdvSnap   [ProgID:
]{style="font-weight: bold;"}GeoMedia.AdvancedSnapService

+------------------------------+-------------------------------+-----+
| Properties:                  |                               |     |
+------------------------------+-------------------------------+-----+
| AnchorPoint                  | Point                         | r/w |
+------------------------------+-------------------------------+-----+
| FixedHeight                  | Double                        | r/w |
+------------------------------+-------------------------------+-----+
| IntersectingObject           | Object                        | w   |
+------------------------------+-------------------------------+-----+
| ParallelGeometry             | Object                        | w   |
+------------------------------+-------------------------------+-----+
| RasterNoiseTolerance         | Double                        | r/w |
+------------------------------+-------------------------------+-----+
| RasterSnapTolerance          | Double                        | r/w |
+------------------------------+-------------------------------+-----+
| RasterSnapTypes              | Integer                       | r/w |
+------------------------------+-------------------------------+-----+
| SnapHeightMode               | SnapHeightConstants           | r/w |
+------------------------------+-------------------------------+-----+
| SnappingGeometry             | Object                        | w   |
+------------------------------+-------------------------------+-----+
| SnapTolerance                | Double                        | r/w |
+------------------------------+-------------------------------+-----+
| SnapTypes                    | Integer                       | r/w |
+------------------------------+-------------------------------+-----+

 

+------------------------------+----------------------+
| Methods:                     |                      |
+------------------------------+----------------------+
| FindAllSnapPoints            | \[in\] Object        |
|                              | locatedObject,\      |
|                              | \[in\] Object        |
|                              | Point,\              |
|                              | \[in\] Object        |
|                              | ParentGeometry,\     |
|                              | \[in\] Object        |
|                              | SnapGeometry,\       |
|                              | \[in\] Object        |
|                              | SnapPoint,\          |
|                              | \[in\] Integer       |
|                              | SnapType,\           |
|                              | \[in\] Double        |
|                              | snapDistance,\       |
|                              | \[in\] Integer       |
|                              | keyPointIndex,\      |
|                              | \[in\] Integer       |
|                              | keyPointTotalIndex,\ |
|                              | \[out\] Boolean      |
|                              | Status               |
+------------------------------+----------------------+
| GetClosedSymbolSize          | \[in\] Double        |
|                              | minimumSize,\        |
|                              | \[in\] Double        |
|                              | maximumSize          |
+------------------------------+----------------------+
| GetOpenSymbolSize            | \[in\] Double        |
|                              | minimumSize,\        |
|                              | \[in\] Double        |
|                              | maximumSize          |
+------------------------------+----------------------+
| SetClosedSymbolSize          | \[in\] Double        |
|                              | minimumSize,\        |
|                              | \[in\] Double        |
|                              | maximumSize          |
+------------------------------+----------------------+
| SetOpenSymbolSize            | \[in\] Double        |
|                              | minimumSize,\        |
|                              | \[in\] Double        |
|                              | maximumSize          |
+------------------------------+----------------------+
| SnapToGeometry               | \[in\] Object        |
|                              | geometry,\           |
|                              | \[in\] Object        |
|                              | Point,\              |
|                              | \[in\] Object        |
|                              | SnapGeometry,\       |
|                              | \[in\] Object        |
|                              | SnapPoint,\          |
|                              | \[in\] Integer       |
|                              | SnapType,\           |
|                              | \[in\] Double        |
|                              | snapDistance,\       |
|                              | \[in\] Integer       |
|                              | keyPointIndex,\      |
|                              | \[in\] Integer       |
|                              | keyPointTotalIndex,\ |
|                              | \[out\] Boolean      |
|                              | Status\              |
|                              | \[out\] Variant      |
|                              | snapLine             |
+------------------------------+----------------------+
| SnapToLocatedObject          | \[in\] Object        |
|                              | locatedObject,\      |
|                              | \[in\] Object        |
|                              | Point,\              |
|                              | \[in\] Object        |
|                              | ParentGeometry,\     |
|                              | \[in\] Object        |
|                              | SnapGeometry,\       |
|                              | \[in\] Object        |
|                              | SnapPoint,\          |
|                              | \[in\] Integer       |
|                              | SnapType,\           |
|                              | \[in\] Double        |
|                              | snapDistance,\       |
|                              | \[in\] Integer       |
|                              | keyPointIndex,\      |
|                              | \[in\] Integer       |
|                              | keyPointTotalIndex,\ |
|                              | \[out\] Boolean      |
|                              | Status\              |
|                              | \[out\] Variant      |
|                              | snapLine             |
+------------------------------+----------------------+
