**SnapType Constants**

**Constant Value Meaning**

*gmssOnElement* 0 Snap return type is on the element (not a vertex,
endpoint, \...) ****

gmssOnVertex 1 Snap return type is on a vertex.

***gmssOnEndVertex*** 2 Snap return type is on an endpoint of a
linestring.

***gmssOnOrigin*** 1001 Snap return type is on an origin.

***gmssOnCorner*** 1002 Snap return is on a corner.

***gmssOnMidPoint*** 1003 Snap return is on the midpoint of an arc or a
segment of a rectangle.

***gmssOnEndPoint*** 1004 Snap return is on an endpoint of a line.

***gmssOnDerivedMidPoint*** 1006 Snap return is on a derived midpoint of
a segment of a line or linestring. The line or linestring segment does
not contain a vertex at this midpoint.

***gmssOnElementParallel*** 1100 Snap return is on element and parallel
to linear segment contained by the property ParallelGeometry.
ParallelGeometry.

***gmssOnParallel*** 1101 Snap return is parallel to linear segment
contained by the property ParallelGeometry.

***gmssOnIntersection*** 1201 Snap return is at the intersection of
lines.

***gmssOnTangent*** 1202 The SnappingGeometry is tangent to a linear
segment.

***gmssOnPerpendicular*** 1203 The SnappingGeometry is perpendicular to
a linear segment.

***gmssNotSnapped*** -1 Designates input point was not snapped.

**Priority of vector snaps from Highest to Lowest**

1.  OnEndOfLine
2.  OnVertex
3.  OnOrigin
4.  OnCorner
5.  OnMidPoint
6.  OnDerivedMidPoint
7.  OnIntersection
8.  OnElementParallel
9.  OnParallel
10. OnTangent
11. OnPerpendicular
12. OnElement

The snaps have an implied priority. OnEndOfLine, OnVertex, OnOrigin,
OnCorner, OnMidPoint, and OnDerivedMidPoint have a higher priority than
OnIntersection, OnElementParallel, OnParallel and OnElement and are
chosen based on smallest snap distance. The remaining priority is as
follows: OnIntersection, OnElementParallel, OnParallel, OnTangent,
OnPerpendicular, and OnElement.

**Note**: You enable both the gmssOnMidPoint and gmssOnDerivedMidPoint
snaps by enabling the Midpoint Snap on the control.
