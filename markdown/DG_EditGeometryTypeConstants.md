# EditGeometryTypeConstants

All calls to the EditGeometry operation require that the **Recordset**
and **EditType** properties be set. Therefore, these properties are not
repeated in the *Properties Used* column below. The
**GeometryFieldName** property is optional (if it is not set, the
primary geometry field is used) so this property is also not repeated.

**Name**

**Value**

**Description**

**Properties Used**

*GmegtDeleteGeometry*

  1

Used in conjunction with the **Indices** property to delete
subgeometries from the **Holes** collection of a **BoundaryGeometry** or
a **GeometryCollection**. The **Indices** property specifies which
subgeometry to delete. If the **Indices.count** property is zero, the
operation nulls the value of the geometry field.

Supported Geometry types: All

Indices

*GmegtMoveGeometry*

  2

Moves the geometry by the offset specified by the *Offsets(1)* value.

Supported Geometry types: All

Offsets

*gmegtReorderGeometry*

  3

Reorders the component geometries in a **GeometryCollection**. The
component to reorder is defined using the **Indices** property. The
*Indices(1)* value is the index of the component to reorder and the
*Indices(2)* value is the index before which to insert the component.

Supported Geometry types: **GeometryCollection**, **BoundaryGeometry**
(Reordering with respect to a BoundaryGeometry refers to the geometries
contained within the **Holes** collection.)

Indices

*gmegtReverseGeometry*

  4

Reverses the direction of the vertices in a geometry.

Supported Geometry types: All

 

*gmegtRotateGeometry*

  5

Rotates a geometry by an angle specified by the **Angle** property about
a given point specified by the **AnchorPoint** property.

Supported Geometry types: All

AnchorPoint\
Angle

*gmegtSpinGeometry*

  6

Spins a geometry by an angle specified by the **Angle** property. The
resulting angle or orientation value is calculated based on the value
specified by the **AngleMode** property.

- If the **AngleMode** property value is *gmegoAngleModeRelative*: The
  resulting orientation is calculated with respect to the current
  orientation of the geometry. The snapshots below describe the result
  of the spin operation using the relative **AngleMode**. The geometry
  is oriented at 90 degrees before the spin.

  ![](eg1.gif){vspace="0" hspace="0" border="0"}

  The snapshot below shows the resulting orientation of the geometry
  after being spun at a relative angle of 45 degrees.

  ![](eg2.gif){vspace="0" hspace="0" border="0"}

- If the AngleMode property value is *gmegoAngleModeAbsolute*: The
  resulting orientation is calculated with respect to the positive
  X-axis. The snapshots below describe the result of the spin operation
  using the absolute **AngleMode**. The geometry is oriented at 90
  degrees before the spin.

  ![](eg1.gif){vspace="0" hspace="0" border="0"}

  The snapshot below shows the resulting orientation of the geometry
  after being spun at an absolute angle of 45 degrees.

  ![](eg3.gif){vspace="0" hspace="0" border="0"}

  If the Indices collection is not empty, only the individual items
  (such as a point geometry or text point geometry) in the geometry are
  spun as identified by the values in the Indices collection. If the
  Indices collection is empty, the spin will be applied to all items in
  a collection.

  Supported Geometry types: **PointGeometry**,
  **OrientedPointGeometry**, **TextPointGeometry**,
  **GeometryCollection** (The **GeometryCollection** must contain either
  **PointGeometry**, **OrientedPointGeometry** or **TextPointGeometry**
  types.)

Angle

*gmegtEditGeometry*

  7

Edits the geometry by applying the *Offsets(i)* value to vertices in the
geometry specified by the *Indices(i)* value.

Supported Geometry types: All

Indices\
Offsets

*gmegtTrimGeometry*

  8

Trims a geometry from an end point specified by the *Indices(1)* value
to a point on the geometry specified by the *NewPoints(1)* value.

Supported Geometry Types: **LineGeometry**, **ArcGeometry**,
**PolylineGeometry**, **CompositePolylineGeometry** (Works on any of
these geometries contained in a **GeometryCollection**.)

Indices\
NewPoints

*gmegtExtendGeometry*

  9

Extends a geometry from an end point specified by the *Indices(1)* value
to a point specified by the *NewPoints(1)* value. If the geometry type
to extend is linear (not an arc), the point to which to extend must be
colinear with the segment to extend. If the geometry type is an arc, the
point to extend must be on the circular projection of the arc.

Supported Geometry Types: **LineGeometry**, **ArcGeometry**,
**PolylineGeometry**, **CompositePolylineGeometry** (Works on any of
these geometries contained in a **GeometryCollection**.) Note:
Currently, this edit type is not implemented.

Indices\
NewPoints

*gmegtPartialDeleteGeometry*

  10

Deletes a portion of a geometry between two defined points. The points
must be on the geometry and are specified by the *NewPoints(1)* and
*NewPoints(2)* values.

Supported Geometry Types: **LineGeometry**, **ArcGeometry**,
**PolylineGeometry**, **CompositePolylineGeometry** (Works on any of
these geometries contained in a **GeometryCollection**.)

NewPoints

*gmegtDeleteVertex*

  11

Deletes one or more specified vertices on a geometry. The vertices are
specified using the **Indices** property.

Supported Geometry Types: **PolylineGeometry**, **PolygonGeometry**,
**CompositePolylineGeometry**, **CompositePolygonGeometry**,
**BoundaryGeometry** (Works on any of these geometries contained in a
**GeometryCollection**: **PointGeometry**, **OrientedPointGeometry**,
and **TextPointGeometry**.)

Indices

*gmegtInsertVertex*

  12

Inserts a vertex, specified by the *NewPoints(1)* value, into a
geometry. The *Indices(1)* value specifies after which vertex in the
geometry to insert the new point.

Supported Geometry Types: **PolylineGeometry**, **PolygonGeometry**,
**CompositePolylineGeometry**, **CompositePolygonGeometry**, and
**BoundaryGeometry**. (Works on any of these geometries contained in a
**GeometryCollection**.)

Indices\
NewPoints

*gmegtMoveVertex*

  13

Moves one or more specified vertices on a geometry by the first value in
the **Offsets** collection. The vertices are specified using the
**Indices** property.

Supported Geometry Types: **ArcGeometry**, **LineGeometry**,
**PolylineGeometry**, **PolygonGeometry**, **RectangleGeometry**,
**PointGeometry**, **TextPointGeometry**, **OrientedPointGeometry**,
**CompositePolylineGeometry**, **CompositePolygonGeometry**,
**BoundaryGeometry** (Works on any of these geometries contained in a
**GeometryCollection**.)

Indices\
Offsets

*gmegtEditHeight*

  14

Edits the z value of one or more vertices on a geometry. The vertices
are specified using the **Indices** property. Moves the vertices to the
absolute position specified by the **Height** property.

Supported Geometry Types: **ArcGeometry**, **LineGeometry**,
**PolylineGeometry**, **PolygonGeometry**, **RectangleGeometry**,
**PointGeometry**, **TextPointGeometry**, **OrientedPointGeometry**,
**CompositePolylineGeometry**, **CompositePolygonGeometry**,
**BoundaryGeometry** (Works on any of these geometries contained in a
GeometryCollection.)

Indices\
Height

*gmegtEditHeightRelative*

  15

Similar to *gmegtEditHeight*, except that the move is a relative move
from the individual vertex\'s original position.

Indices\
Height
