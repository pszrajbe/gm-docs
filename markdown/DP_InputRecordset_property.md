# InputRecordset Property

### Description

The **InputRecordset** property sets or gets the recordset to be
filtered. Only a subset of the rows in the **InputRecordset** will be
passed through. Some rows will be filtered out. Exactly which rows are
filtered is determined by the other properties of the
**ValueListFilterPipe**.

### Syntax

object.**InputRecordset**

### Elements

**object**

Required. The **ValueListFilterPipe** object.

### DataType

Read/Write **GRecordset** object

### Remarks

This property is required before the **OutputRecordset** can be
referenced.
