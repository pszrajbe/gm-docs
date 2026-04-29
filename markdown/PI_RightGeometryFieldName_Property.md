# RightGeometryFieldName Property

### Description

The **RightGeometryFieldName** property sets or gets the field name in
the right recordset, whose geometries are to be intersected with the
left recordset.

### Syntax

object.**RightGeometryFieldName**

### Elements

**object**

Required. The **SpatialIntersectionPipe** object.

### DataType

Read-Write string

### Remarks

This property is required before the **OutputRecordset** can be
referenced. The coordinate system of this field must match that of the
**LeftGeometryFieldName**.

**IMPORTANT**: The **OutputGeometryFieldName** must be a different name
than either the input **LeftGeometryFieldName** or the
**RightGeometryFieldName** on the **SpatialIntersectionPipe.**
