# OutputRecordset Property

### Description

The **OutputRecordset** property generates the output recordset, which
contains all of the original fields contained in the input recordset,
plus one additional field, a Boolean field that indicates the existence
of conflicts.

### Syntax

object.**OutputRecordset**

### Elements

**object**

Required. The **ConflictDetectionPipe** object.

### DataType

Read-Write GRecordset object

### Remarks

The output recordset is generated automatically when the OutputRecordset
property is referenced. Therefore, all required properties *which do not
have defaults* must be set before referencing the OutputRecordset
property.
