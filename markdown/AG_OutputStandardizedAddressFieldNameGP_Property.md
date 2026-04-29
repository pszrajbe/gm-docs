# OutputStandardizedAddressFieldName Property

### Description

The **OutputStandardizedAddressFieldName** property is used to assign
the name of the field that is created in the output recordset that is
used to report the address value as determined by the address parsing
and standardization process.

### Syntax

object.**OutputStandardizedAddressFieldName**

### Elements

**object**

Required. The **GeocodePipe** object.

### DataType

Read-Write String

### Remarks

This property is optional and has no default value.

This field, OutputStandardizedAddressField, is populated with the value
constructed from the address elements passed to the engine. The address
element values are delimited by a string as specified by the following
registry key value:

HKEY_CURRENT_USER\\Software\\Intergraph\\\<product\>\\\<Version\>\\PreferenceSet\\GeocodeAddressDelimiter

The default value of the delimiter in the absence of the above registry
key is *space*.
