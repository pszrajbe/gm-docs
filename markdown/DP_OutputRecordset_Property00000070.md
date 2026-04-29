# OutputRecordset Property

### Description

The **OutputRecordset** property generates the output recordset. The
output recordset is determined by applying the spatial filter and
operator on the input recordset geometry data.

### Syntax

object.**OutputRecordset**

### Elements

**object**

Required. The **SpatialFilterPipe** object.

### DataType

Read-only **GRecordset**

### Remarks

All required properties must be set before referencing this property.
Otherwise an error is raised.
