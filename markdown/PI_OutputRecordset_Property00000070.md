# OutputRecordset Property

### Description

The **OutputRecordset** property generates the output recordset, which
contains all of the original fields contained in the input recordsets.
It also contains the output intersection geometry field and the status
field, which gives explanatory text in the case of a failure to
calculate the intersected geometry.

### Syntax

object.**OutputRecordset**

### Elements

**object**

Required. The **SpatialIntersectionPipe** object.

### DataType

Read-only **GRecordset** object

### Remarks

The output recordset is generated automatically when the
**OutputRecordset** property is referenced. Therefore, all required
properties *which do not have defaults* must be set before referencing
this property.
