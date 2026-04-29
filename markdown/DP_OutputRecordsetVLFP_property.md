# OutputRecordset Property

### Description

The **OutputRecordset** property generates the output recordset, which
contains all of the original fields that are contained in the input
recordset. The number of rows in the output recordset is dependent on
the input recordset and the values in the ValueList array.

### Syntax

object.**OutputRecordset**

### Elements

**object**

Required. The **ValueListFilterPipe** object.

### DataType

Read-only **GRecordset** object

### Remarks

The output recordset is generated automatically when the
**OutputRecordset** property is referenced. Therefore, all required
properties which do not have defaults must be set before referencing
this property.
