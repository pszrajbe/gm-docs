# EventType Property

### Description

The **EventType** property gets or sets the type of the input event
recordset.

### Syntax

object.**EventType**

### Elements

**object**

Required. The **LRSEventOccurrencePipe** object.

### DataType

Read-Write Long integer

### Remarks

The **EventType** property is required before the **OutputRecordset**
can be referenced. The following constants may be used for this
property:

1.  *gmnPointEvents* = 1
2.  *gmnLinearEvents* = 2

The default value for the property is *gmnPointEvents*.
