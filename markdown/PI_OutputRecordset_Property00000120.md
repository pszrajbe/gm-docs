# OutputRecordset Property

### Description

The **OutputRecordset** property generates the output recordset.

### Syntax

object.**OutputRecordset**

### Elements

**object**

Required. The **AggregationPipe** object.

### DataType

Read-only **GRecordset** object

### Remarks

The output recordset is generated automatically when the
**OutputRecordset** property is referenced. Therefore, all required
properties *which do not have defaults* must be set before referencing
this property.
