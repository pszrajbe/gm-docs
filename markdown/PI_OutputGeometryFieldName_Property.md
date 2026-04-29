# OutputGeometryFieldName Property

### Description

The **OutputGeometryFieldName** property sets or gets the name of the
field in the output recordset which contains the output buffer geometry.

### Syntax

object.**OutputGeometryFieldName**

### Elements

**object**

Required. The **BufferPipe** object.

### DataType

Read-Write String

### Remarks

This property is required before the **OutputRecordset** can be
referenced. This property cannot be changed when **OutputRecordset** is
referenced and is opened.
