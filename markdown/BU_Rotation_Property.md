# Rotation Property

### Description

The **Rotation** property sets or gets the rotation angle (in degrees)
of the **RectangleGeometry** or **TextPointGeometry** object. This angle
is measured counterclockwise from the origin point. The following
illustration shows the effects of different stored rotation angles on a
rectangular feature.

![](RectRot.gif){border="0" width="359" height="105"}

### Syntax

object.**Rotation**

### Elements

**object**

Required. The **RectangleGeometry** or **TextPointGeometry** object.

### DataType

Read-write Double

### Remarks

The new rotation angle is not stored until the applicable record is
updated with the new geometry. The
**GeometryStorageService**.**SetGeometry** method can be used to update
the record. The **GeometryStorageService**.**GeometryToStorage** can be
used to create a geometry blob that can be set in the record's geometry
field's value.
