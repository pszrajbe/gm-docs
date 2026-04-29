# OutputRecordset Property

### Description

The **OutputRecordset** property returns a filtered recordset. The
filter criterion is set by the **Filter** property.

### Syntax

object.**OutputRecordset**

### Elements

**object**

Required. The **AttributeFilterPipe** object.

### DataType

Read-only **GRecordset** object

### Remarks

The output recordset is automatically generated when the
**OutputRecordset** property is referenced. Therefore the
**InputRecordset** and **Filter** properties must be assigned before
referencing the **OutputRecordset** property.
