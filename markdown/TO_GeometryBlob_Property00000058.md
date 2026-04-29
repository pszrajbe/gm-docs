# GeometryBlob Property

### Description

The **GeometryBlob** property returns a GDO geometry blob for the edge,
node, or face, depending on the calling object (**TopoEdge**,
**TopoNode**, or **TopoFace**, respectively).

### Syntax

object.**GeometryBlob**

### Elements

**object**

Required. The **TopoEdge, TopoNode,** or **TopoFace** object.

### DataType

Read-only VARIANT

### Remarks

If called by **TopoEdge**:

The blob is a **PolylineGeometry**, **ArcGeometry**, or
**CompositePolylineGeometry**, as appropriate, whichever is the simplest
form of representation. The direction of the edge will be from start
node to end node.

If called by **TopoNode**:

The blob is an **OrientedPointGeometry**. The orientation of the node
will be that of the corresponding input point feature, if there is
exactly one. In the event that there is more than one input point
feature corresponding to this node, the orientation will be that of the
first input point feature. If there are no corresponding input point
features, then the orientation is zero.

If called by **TopoFace**:

The blob is a **PolygonGeometry**, **CompositePolygonGeometry**, or
**BoundaryGeometry**, as appropriate, whichever is the simplest form of
representation. In the case of the unbounded face (face 0), it returns
holes of the unbounded face as a geometry collection of polygons that
represent the holes. If there is only one hole in the unbounded face, it
is returned as a single polygon without a redundant geometry collection.
The returned polygons are counterclockwise-oriented since they represent
holes.

Dangling edges and isolated nodes within the face are not returned.
