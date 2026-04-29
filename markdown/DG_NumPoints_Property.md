# NumPoints Property

### Description

The **NumPoints** property returns the number of points in the current
segment of the geometry being digitized.

### Syntax

object.**NumPoints**

### Elements

**object**

Required. The **GeometryPlacementService** object.

### DataType

Read-Only long

### Remarks

When digitizing simple geometries, the **NumPoints** property returns
the number of points in the geometry. However, if the geometry is a
collection, composite, or has a coincident section, this property
returns the number of points in the current segment of the geometry.
