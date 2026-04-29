**PlacementMode Constants**

Constant Value GeomType Meaning

*gmgpsPointByPoint* 10 Point. Point for origin. Places non-oriented
points.

***gmgpsOrientedPointByPointAndAngle*** 20 Oriented Point. Single point
input using Angle for orientation.

***gmgpsOrientedPointByTwoPoints*** 21 Oriented Point. First point for
location, Second for orientation.

***gmgpsOrientedPointBySegmentAngle*** 22 Oriented Point. Single point
input using snapped segment angle for orientation.

***gmgpsLineByTwoPoints*** 30 Two Point Line. For two point lines.

***gmgpsPolylineByMultiplePoints*** 40 Polyline. Sequence of points.

***gmgpsPolylineByAngle*** 41 Polyline. Sequence of points snapped to an
incremental angle.

***gmgpsPolylineByAbsoluteAngle*** 31 Polyline. Sequence of points
snapped to an absolute angle.

***gmgpsPolyLineByMultipleOrthogonalPoints*** 42 Polyline. Sequence of
points, with segments placed orthogonal to the previous segment.

***gmgpsArcByThreePoints*** 50 Arc. First point for begin point, second
point for midpoint, third point for endpoint.

***gmgpsArcByDynamicMidpoint*** 51 Arc. First point for begin point,
second point for endpoint, third point for midpoint.

***gmgpsArcByCenter*** 52 Arc. If the arc being placed is the first
segment of the geometry, the first point defines the arc center, the
second point defines the begin point, and the third point defines sweep
angle. Otherwise, if the arc being placed is not the first segment of
the geometry, the first point defines arc center, and the second point
defines the sweep angle and the begin point of the arc is the last point
of the last segment of the geometry.

***gmgpsRectangleByTwoPoints*** 60 Polygon with rectangular shape. Two
points define two opposite corner points of the rectangle.

***gmgpsRectangleByTwoPointsAndAngle*** 61 Polygon with rectangular
shape. Two points define two opposite corner points of the rectangle,
Angle for orientation of the rectangle.

***gmgpsRectangleByThreePoints*** 62 Polygon with rectangular shape.
First point P1 defines one corner point of the rectangle, second point
P2 defines orientation and another corner point of the rectangle (i.e.,
line P1P2 defines one edge of the rectangle), third point P3 defines the
other edge perpendicular to the edge P1P2. In particular, point P3 will
be projected to the edge that is perpendicular to edge P1P2 and the
projected point defines the corner point opposite to P1. The figure
below illustrates the three Points and the defined rectangle.

![](GPSplaceconst.gif){vspace="0" hspace="0" border="0"}

***gmgpsPolygonByMultiplePoints*** 70 Polygon. Sequence of points,
automatically closes area.

***gmgpsPolygonByAngle*** 71 Polygon. Sequence of points snapped to an
angle, automatically closes area.

***gmgpsPolygonByMultipleOrthogonalPoints*** 72 Polygon. Sequence of
points, with segments placed orthogonal to the previous segment,
automatically closes area.

***gmgpsPolygonByAbsoluteAngle*** 73 Polygon. Sequence of points snapped
to an absolute angle, automatically closes area.

***gmgpsTextPointByPointTextAndAngle*** 80 Text. Point for origin, Angle
for orientation, Text for string.

***gmgpsRichTextPointByPointRichTextandAngle*** 81 Text. Point for
origin, Angle for orientation, Text for Rich Text string.
