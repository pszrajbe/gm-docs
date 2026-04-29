# OutputRecordset Property

### Description

The **OutputRecordset** property generates the output recordset, which
contains all of the original fields contained in the input recordset as
well as the status field which gives explanatory text in the case of a
failure to determine the spatial relationship.

### Syntax

object.**OutputRecordset**

### Elements

**object**

Required. The **SpatialSubsetPipe** object.

### DataType

Read-only **GRecordset** object

### Remarks

The output recordset is generated automatically when the
**OutputRecordset** property is referenced. Therefore, all required
properties that do not have defaults must be set before referencing the
**OutputRecordset** property.
