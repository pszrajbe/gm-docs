# OutputRecordset Property

### Description

The **OutputRecordset** property returns the output recordset. The
recordset is produced according to the specified query criteria (table,
filter, and spatial filter property values) when the **OutputRecordset**
is referenced.

### Syntax

object.**OutputRecordset**

### Elements

**object**

Required. The **OriginatingPipe** object.

### DataType

Read-only **GRecordset** object

### Remarks

At minimum, the **Table** property must be set before the
**OutputRecordset** property is referenced. This results in a recordset
that contains all records of the specified table. To restrict the
recordset, set the filter and/or spatial filter properties before the
**OutputRecordset** property is referenced.
