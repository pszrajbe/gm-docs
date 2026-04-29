# LeftGeometryFieldName Property

### Description

The **LeftGeometryFieldName** property sets or gets the field name in
the left recordset, which contains the geometry to be intersected.

### Syntax

object.**LeftGeometryFieldName**

### Elements

**object**

Required. The **SpatialIntersectionPipe** object.

### DataType

Read-Write string

### Remarks

This property is required before the **OutputRecordset** can be
referenced. The coordinate system of this field must match that of the
**RightGeometryFieldName**.

**IMPORTANT**: The **OutputGeometryFieldName** must be a different name
than either the input **LeftGeometryFieldName** or the
**RightGeometryFieldName** on the **SpatialIntersectionPipe.**
