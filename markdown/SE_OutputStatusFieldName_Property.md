# OutputStatusFieldName Property

### Description

The **OutputStatusFieldName** property specifies the name of the output
recordset field containing a status description.

### Syntax

object.**OutputStatusFieldName**

### Elements

**object**

Required. The **CoordGeocodePipe** object.

### DataType

Read-Write String

### Remarks

This field contains a null value for successfully geocoded coordinates.
It contains an error description for coordinates that are not
successfully geocoded.
