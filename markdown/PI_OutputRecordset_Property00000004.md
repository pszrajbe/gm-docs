# OutputRecordset Property

### Description

The **OutputRecordset** property generates the output recordset, which
contains all of the original fields contained in the input recordset. In
addition, it also contains a new geometry field containing the center
points for each record.

### Syntax

object.**OutputRecordset**

### Elements

**object**

Required. The **CenterPointPipe** object.

### DataType

Read-only **GRecordset** object

### Remarks

The output recordset is generated automatically when the
**OutputRecordset** property is referenced. Therefore, all required
properties *which do not have defaults* must be set before referencing
the **OutputRecordset** property. These properties include
**InputRecordset** and **InputGeometryFieldName**.
