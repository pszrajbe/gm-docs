**TemporaryPlacementMode Constants**

Constant Value GeomType Meaning

*gmgpsDefaultPlacement* 1 Any. Default behavior for selected
PlacementMode.

***gmgpsVertexByDistanceAlongFeature*** 2 Segment/Arc. Cursor snapped to
line/area, Distance and DistanceAlongFeatureDirection to define vertex
along line/area, Point to determine vertex.

***gmgpsVertexPerpendicularFrom*** 3 Segment/Arc. Last vertex already
snapped to line/area, Point to define vertex perpendicular to line/area
at snap point.

***gmgpsVertexPerpendicularTo*** 4 Segment/Arc. Point snapped to
line/area, Point to define vertex on segment perpendicular to line/area
at snap point.

***gmgpsGeometryByCoincidence*** 5 Polyline/Arc/Composite Polyline.
Geometry is extracted and copied from the last digitized point to the
point specified on the selected geometry.

***gmgpsCloseOrthogonal*** 6 Polyline/Polygon/Composite
Polyline/Composite Polygon. Geometry is closed by making its last
segment to be perpendicular to its first segment which may be trimmed or
extended to make the geometry closed.
