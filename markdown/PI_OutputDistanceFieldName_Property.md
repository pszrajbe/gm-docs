# OutputDistanceFieldName Property

### Description

The **OutputDistanceFieldName** property sets or gets the name of the
field in the output recordset which contains the distance used to
calculate the buffer on the geometry in the input recordset.

### Syntax

object.**OutputDistanceFieldName**

### Elements

**object**

Required. The **BufferPipe** object.

### DataType

Read-Write String

### Remarks

If provided, the output distance (range) will be placed in the field.
This property cannot be changed when **OutputRecordset** is referenced
and is opened.
