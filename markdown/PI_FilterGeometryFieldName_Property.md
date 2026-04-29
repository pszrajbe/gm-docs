# FilterGeometryFieldName Property

### Description

The **FilterGeometryFieldName** property sets or gets the field name in
the filter recordset whose geometries are to be used in filtering.

### Syntax

object.**FilterGeometryFieldName**

### Elements

**object**

Required. The **SpatialSubsetPipe** object.

### DataType

Read-Write String

### Remarks

This property is required before the **OutputRecordset** can be
referenced. The coordinate system of this field must match that of the
**InputGeometryFieldName**.
