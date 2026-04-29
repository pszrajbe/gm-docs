# BoundaryGeometry Object

### Description

The **BoundaryGeometry** object represents an area feature containing
holes. It has two properties: an exterior geometry and a collection of
holes.

Typically, the exterior geometry is a **PolygonGeometry** (although it
may be a closed **PolylineGeometry**) and defines the boundary geometry
extents. It is created separately from the **BoundaryGeometry** object
and is then assigned to the **BoundaryGeometry**.**Exterior** property.

The collection of holes is a **GeometryCollection** object. It is
automatically created when the **BoundaryGeometry** is created. It is
stored in the **BoundaryGeometry**.**Holes** property.

### Remarks

Initially, the **Holes** collection has no members. Holes are geometry
objects that are completely contained within the area of the exterior
geometry and must not overlap each other. They are created apart from
the **BoundaryGeometry** object and are then added to the
**BoundaryGeometry**.**Holes** collection by using the
**BoundaryGeometry**.**Holes**.**Add** method.
