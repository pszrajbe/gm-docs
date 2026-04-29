# OutputRecordset Property

### Description

The **OutputRecordset** property generates the output recordset, which
contains all of the original fields contained in the Event recordset. In
addition, it also contains new fields that contain the new event field
values and a status field.

### Syntax

object.**OutputRecordset**

### Elements

**object**

Required. The **LRSEventConversionPipe** object.

### DataType

Read-Only GRecordset object

### Remarks

The output recordset is generated automatically when the
**OutputRecordset** property is referenced. Therefore, all required
properties which do not have defaults must be set before referencing the
**OutputRecordset** property.
