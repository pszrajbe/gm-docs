# OutputRecordset Property

### Description

The **OutputRecordset** property returns the input recordset in a sorted
order. The sort order is determined by the **SortKey** objects and order
in which they exist in the assigned **SortKeys** collection.

### Syntax

object.**OutputRecordset**

### Elements

**object**

Required. The **SortPipe** object.

### DataType

Read-only **GRecordset** object

### Remarks

The output recordset is automatically generated when the
**OutputRecordset** property is referenced. Therefore, the
**InputRecordset** and **SortKey** properties must be assigned before
referencing the **OutoutRecordset** property.
