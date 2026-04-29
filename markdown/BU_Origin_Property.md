# Origin Property

### Description

The **Origin** property extends the **Point** object properties to the
container object. These properties set or get the X, Y, and Z
coordinates for the stored point geometry.

### Syntax

object.**Origin**

### Elements

**object**

Required. The **ArcGeometry**, **OrientedPointGeometry**,
**PointGeometry**, **RectangleGeometry**, or **TextPointGeometry**
object.

### DataType

Read-write **Point** object

### Remarks

For many geometry objects, the **Origin** property sets a point of
reference. This origin point is used to determine alignment, rotation,
height and width, normal vectors, and so forth.
