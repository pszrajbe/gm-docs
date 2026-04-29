# SnapService

[SnapService ]{style="font-weight: bold;"}provides the capability to
snap to geometric elements and enable the command writer to change the
cursor glyph to indicate the relationship to an element.

[Typelib: ]{style="font-weight: bold;"}PClient   [ProgID:
]{style="font-weight: bold;"}GeoMedia.SnapService

  ------------------------------------------- --------- -----
  [Properties:]{style="font-weight: bold;"}              
  AnchorPoint                                 Point     r/w
  IntersectingObject                          Object    w
  ParallelGeometry                            Object    w
  RasterNoiseTolerance                        Double    r/w
  RasterSnapTolerance                         Double    r/w
  RasterSnapTypes                             Integer   r/w
  SnappingGeometry                            Object    w
  SnapTolerance                               Double    r/w
  SnapTypes                                   Integer   r/w
  ------------------------------------------- --------- -----

 

+----------------------------------------+----------------------+
| [Methods:]{style="font-weight: bold;"} |                      |
+----------------------------------------+----------------------+
| FindAllSnapPoints                      | \[in\] IDispatch     |
|                                        | locatedObject,\      |
|                                        | \[in\] point point,\ |
|                                        | \[out\] IDispatch    |
|                                        | parentGeometry,\     |
|                                        | \[out\]              |
|                                        | GeometryCollection   |
|                                        | snapGeometry,\       |
|                                        | \[out\] Points       |
|                                        | snapPoint,\          |
|                                        | \[out\] Object       |
|                                        | snapType,\           |
|                                        | \[out\] Object       |
|                                        | snapDistance,\       |
|                                        | \[out\] Object       |
|                                        | keyPointIndex,\      |
|                                        | \[out\] Object       |
|                                        | keyPointTotalIndex   |
+----------------------------------------+----------------------+
| GetClosedSymbolSize                    | \[out\] Double       |
|                                        | minimumSize,\        |
|                                        | \[out\] Double       |
|                                        | maximumSize          |
+----------------------------------------+----------------------+
| GetOpenSymbolSize                      | \[out\] Double       |
|                                        | minimumSize,\        |
|                                        | \[out\] Double       |
|                                        | maximumSize          |
+----------------------------------------+----------------------+
| SetClosedSymbolSize                    | \[in\] Double        |
|                                        | minimumSize,\        |
|                                        | \[in\] Double        |
|                                        | maximumSize          |
+----------------------------------------+----------------------+
| SetOpenSymbolSize                      | \[in\] Double        |
|                                        | minimumSize,\        |
|                                        | \[in\] Double        |
|                                        | maximumSize          |
+----------------------------------------+----------------------+
| SnapToGeometry                         | \[in\] IDispatch     |
|                                        | Geometry,\           |
|                                        | \[in\] point point,\ |
|                                        | \[out\] IDispatch    |
|                                        | snapGeometry,\       |
|                                        | \[out\] point        |
|                                        | snapPoint,\          |
|                                        | \[out\] Integer      |
|                                        | snapType,\           |
|                                        | \[out\] Double       |
|                                        | snapDistance,\       |
|                                        | \[out\] Integer      |
|                                        | keyPointIndex,\      |
|                                        | \[out\] Integer      |
|                                        | keyPointTotalIndex,\ |
|                                        | \[out\] Variant      |
|                                        | snapLine             |
+----------------------------------------+----------------------+
| SnapToLocatedObject                    | \[in\] IDispatch     |
|                                        | locatedObject,\      |
|                                        | \[in\] point point,\ |
|                                        | \[out\] IDispatch    |
|                                        | parentGeometry,\     |
|                                        | \[out\] IDispatch    |
|                                        | snapGeometry,\       |
|                                        | \[out\] point        |
|                                        | snapPoint,\          |
|                                        | \[out\] Integer      |
|                                        | snapType,\           |
|                                        | \[out\] Double       |
|                                        | snapDistance,\       |
|                                        | \[out\] Integer      |
|                                        | keyPointIndex,\      |
|                                        | \[out\] Integer      |
|                                        | keyPointTotalIndex,\ |
|                                        | \[out\] Variant      |
|                                        | snapLine             |
+----------------------------------------+----------------------+
