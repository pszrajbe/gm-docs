# OutputRecordset Property

### Description

The **OutputRecordset** property generates the output recordset. This
recordset contains the fields contained in the input recordset. Iit also
contains a new geometry field containing the oriented point
geometry(ies) and a new text field containing a status description for
each record.

### Syntax

object.**OutputRecordset**

### Elements

**object**

Required. The **CoordGeocodePipe** object.

### DataType

Read-only **GRecordset** Object

### Remarks

The output recordset is generated automatically when the
**OutputRecordset** property is referenced. Therefore, all required
properties *(which do not have defaults*) must be set before referencing
the **OutputRecordset** property. These properties include the
**InputRecordset**, **InputFirstCoordFieldName**,
**InputSecondCoordFieldName**, **CoordSystem**,
**OutputGeometryFieldName**, and **OutputStatusFieldName**.
