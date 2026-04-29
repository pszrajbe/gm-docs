# OutputRecordset Property

.

### Description

The **OutputRecordset** property generates the output recordset, which
contains all of the original fields of the input recordset, with the
possible addition of an output status field. The number of rows in the
output recordset depends on the input recordset and the setting of the
**FilterMode** property.

### Syntax

object.**OutputRecordset**

### Elements

**object**

Required. The **FeatureValidationPipe** object.

### DataType

Read-only **GRecordset** object

### Remarks

The output recordset is generated automatically when the
**OutputRecordset** property is referenced. Therefore, all required
properties *which do not have defaults* must be set before referencing
this property.
