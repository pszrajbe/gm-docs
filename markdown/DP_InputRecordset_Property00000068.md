# InputRecordset Property

### Description

The **InputRecordset** property specifies the recordset to be filtered.
All rows passing the spatial filter condition are passed through. All
those which do not are filtered.

### Syntax

object.**InputRecordset**

### Elements

**object**

Required. The **SpatialFilterPipe** object.

### DataType

Read-Write **GRecordset** object

### Remarks

This property should be set before referencing the output recordset.
