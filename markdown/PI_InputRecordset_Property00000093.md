# InputRecordset Property

### Description

The **InputRecordset** property gets or sets the recordset that contains
the feature to be buffered.

### Syntax

object.**InputRecordset**

### Elements

**object**

Required. The **BufferPipe** object.

### DataType

Read-Write GRecordset object

### Remarks

This property is required before the **OutputRecordset** can be
referenced. This property cannot be changed when **OutputRecordset** is
referenced and is opened.
