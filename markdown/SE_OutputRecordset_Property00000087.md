# OutputRecordset Property

### Description

The **OutputRecordset** property generates the output recordset, which
contains all of the original fields contained in the input recordset. In
addition, it also contains a new geometry field of type *gdbGraphic* and
subtype *gdbGraphicsText* containing the text point geometry for each
record.

### Syntax

object.**OutputRecordset**

### Elements

**object**

Required. The **GraphicsTextPipe** object.

### DataType

Read-only **GRecordset** object

### Remarks

The output recordset is generated automatically when the
**OutputRecordset** property is referenced. Therefore, all required
properties which do not have defaults must be set before referencing the
OutputRecordset property. These properties include the
**InputRecordset**, **InputGeometryFieldName**, and
**OutputGeometryFieldName**.
