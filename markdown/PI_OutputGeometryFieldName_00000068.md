# OutputGeometryFieldName Property

### Description

The **OutputGeometryFieldName** property sets or gets the name of the
field in the output recordset, which contains the output intersection
geometry.

### Syntax

object.**OutputGeometryFieldName**

### Elements

**object**

Required. The **SpatialIntersectionPipe** object.

### DataType

Read-Write string

### Remarks

This property is required before the **OutputRecordset** can be
referenced.

**IMPORTANT**: The **OutputGeometryFieldName** must be a different name
than either the input **LeftGeometryFieldName** or the
**RightGeometryFieldName** on the **SpatialIntersectionPipe.**
