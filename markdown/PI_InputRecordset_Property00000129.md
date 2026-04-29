# InputRecordset Property

### Description

The **InputRecordset** property specifies the recordset containing the
geometry for which geometry conflicts will be detected.

### Syntax

object.**InputRecordset**

### Elements

**object**

Required. The **ConflictDetectionPipe** object.

### DataType

Read-Write GRecordset object

### Remarks

An input recordset is required before referencing the output recordset.
Otherwise, an exception will be raised.
