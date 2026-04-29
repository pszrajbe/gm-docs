# InputRecordset Property

### Description

The **InputRecordset** property gets or sets the recordset that contains
the input features.

### Syntax

object.**InputRecordset**

### Elements

**object**

Required. The **SchemaProjectionPipe** object.

### DataType

Read-Write GRecordset object

### Remarks

This property is required before the OutputRecordset can be referenced.
It can be modified until the OutputRecordset has been referenced or
closed.
