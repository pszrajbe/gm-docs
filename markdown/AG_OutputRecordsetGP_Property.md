# OutputRecordset Property

### Description

The **OutputRecordset** property generates the output recordset, which
contains all of the original records and fields that are contained in
the input recordset, plus additional fields as described in the various
**Output\*FieldName** properties.

### Syntax

object.**OutputRecordset**

### Elements

**object**

Required. The **GeocodePipe** object.

### DataType

Read-Only **GRecordset** object

### Remarks

The output recordset is generated automatically when the
**OutputRecordset** property is referenced. Therefore, all required
properties that do not have defaults must be set before referencing this
property.
