# OutputRecordset Property

### Description

The **OutputRecordset** property generates the output recordset, which
contains all of the original fields contained in the Event recordset. In
addition, it also contains a new geometry field that contains the
geometry data that was generated and the output status information.

### Syntax

object.**OutputRecordset**

### Elements

**object**

Required. The **LRSDynamicSegmentationPipe** object.

### DataType

Read-Only GRecordset Object

### Remarks

The output recordset is generated automatically when the
**OutputRecordset** property is referenced. Therefore, all required
properties which do not have defaults must be set before referencing the
**OutputRecordset** property.
