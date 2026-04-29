# OutputMatchStatusFieldName Property

### Description

The **OutputMatchStatusFieldName** property is used to assign the name
of the field that is created in the output recordset that is used to
report status information from the underlying geocoding engine.

### Syntax

object.**OutputMatchStatusFieldName**

### Elements

**object**

Required. The **GeocodePipe** object.

### DataType

Read-Write String

### Remarks

This property is optional and has no default value.

The field created with this name contains status information for each
record. This status information comes directly from the geocoding engine
and may vary by engine.

The status information is intended to convey not only basic information
(for example, success or failure of the match), but also additional
diagnostic information that indicates any uncertainty about the quality
of the match or possible reasons for failure.
