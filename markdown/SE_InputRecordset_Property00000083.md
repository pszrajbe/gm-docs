# InputRecordset Property

### Description

The **InputRecordset** property specifies the recordset containing the
features for which text point geometries are to be generated.

### Syntax

object.**InputRecordset**

### Elements

**object**

Required. The **GraphicsTextPipe** object.

### DataType

Read-Write **GRecordset** object

### Remarks

Specifying the **InputRecordset** property is required before
referencing the output recordset. Otherwise, an error results. The
**GraphicsTextPipe** can accept any recordset containing point
geometries.
