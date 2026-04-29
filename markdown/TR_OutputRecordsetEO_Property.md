# OutputRecordset Property

### Description

The **OutputRecordset** property generates the output recordset that
contains all of the original fields that are contained in the input
event recordset. It also contains the occurrence field that contains the
occurrence values of each event.

### Syntax

object.**OutputRecordset**

### Elements

**object**

Required. The **LRSEventOccurrencePipe** object.

### DataType

Read-Only **GRecordset** object

### Remarks

The output recordset is generated automatically when the
**OutputRecordset** property is referenced. Therefore, all required
properties that do not have defaults must be set before referencing the
**OutputRecordset** property.
