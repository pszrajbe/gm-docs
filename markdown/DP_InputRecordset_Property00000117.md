# InputRecordset Property

### Description

The **InputRecordset** property specifies the recordset filter. All rows
passing the filter condition are passed through. All those which do not
are filtered.

### Syntax

object.**InputRecordset**

### Elements

**object**

Required. The **CustomFilterPipe** object.

### DataType

Read-Write GRecordset object

### Remarks

This property is required before the **OutputRecordset** can be
referenced.
