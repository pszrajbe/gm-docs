# OutputRecordset Property

### Description

The **OutputRecordset** property generates the output recordset. This
recordset contains all of the original fields contained in the input
recordset. It also contains the derived geometry field and a text status
field. The status field stores explanatory text (in the case of a
failure to determine the output geometry).

### Syntax

object.**OutputRecordset**

### Elements

**object**

Required. The **SpatialDifferencePipe** object.

### DataType

Read-only **GRecordset** Object

### Remarks

The output recordset is generated automatically when the
**OutputRecordset** property is referenced. Therefore, all required
properties *which do not have defaults* must be set before referencing
the **OutputRecordset** property. These properties include the
**InputRecordset**, **InputGeometryFieldName**, **MaskRecordset**,
**MaskGeometryFieldName**, **OutputGeometryFieldName**, and
**OutputStatusFieldName**.
