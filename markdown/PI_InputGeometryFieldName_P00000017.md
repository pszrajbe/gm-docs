# InputGeometryFieldName Property

### Description

The **InputGeometryFieldName** property sets or gets the field name in
the input recordset which contains the geometry to be used in filtering.

### Syntax

object.**InputGeometryFieldName**

### Elements

**object**

Required. The **SpatialSubsetPipe** object.

### DataType

Read-Write String

### Remarks

This property is required before the **OutputRecordset** can be
referenced. The coordinate system of this field must match that of the
**FilterGeometryFieldName**.
