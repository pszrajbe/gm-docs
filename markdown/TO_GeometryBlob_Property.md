# GeometryBlob Property

### Description

The **GeometryBlob** property returns a GDO geometry blob for the ring
or for the spatial union, depending on the calling object (**TopoRing**
or **SpatialUnions,** respectively).

### Syntax

object.**GeometryBlob**

### Elements

**object**

Required. The **TopoRing or SpatialUnions** object.

### DataType

Read-only VARIANT

### Remarks

If called by **TopoRing**:

The blob is a **PolygonGeometry** or **CompositePolygonGeometry**, as
appropriate, whichever is the simplest form of representation.

If called by **SpatialUnions**:

The blob may be any of the geometry types output by the **TopoNode**,
**TopoEdge**, and **TopoFace** objects, and will often be a collection.
This property dissolves all internal topological primitives.
Specifically, edge and nodes internal to faces, and nodes internal to
edges, will not appear in the output geometries.
