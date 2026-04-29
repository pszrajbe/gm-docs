# SpatialFilter Property

### Description

The **SpatialFilter** property specifies the geometry blob that is used
for filtering the input recordset\'s geometry data.

### Syntax

object.**SpatialFilter**

### Elements

**object**

Required. The **SpatialFilterPipe** object.

### DataType

Read-Write Variant

### Remarks

This property should be set for filtering the input data. If the value
is VT_EMPTY, the output recordset is same as the input recordset (no
filtering occurs).
