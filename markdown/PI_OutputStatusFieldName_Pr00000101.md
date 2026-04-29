# OutputStatusFieldName Property

### Description

The **OutputStatusFieldName** property sets or gets the name of the
field in the output recordset which contains the status.

### Syntax

object.**OutputStatusFieldName**

### Elements

**object**

Required. The **BufferPipe** object.

### DataType

Read-Write String

### Remarks

If provided, the output status will be placed in the field. The value is
NULL if no error occurred. This property cannot be changed when
**OutputRecordset** is referenced and is opened.
