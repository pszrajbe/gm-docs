# GeometryBlob Property

### Description

The **GeometryBlob** property returns a GDO geometry blob for the chain.

### Syntax

object.**GeometryBlob**

### Elements

**object**

Required. The **TopoChain** object.

### DataType

Read-only VARIANT\*

### Remarks

The resulting geometry can be self-intersecting and even
self-overlapping.

It tries to reproduce the original geometry behavior, except that extra
vertices are inserted in places of intersections; some vertices can be
moved within cleaning tolerance, and so on.
