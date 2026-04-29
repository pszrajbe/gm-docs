# OutputMatchedAddressFieldName Property

### Description

The **OutputMatchedAddressFieldName** property is used to assign the
name of the field that is created in the output recordset that is used
to report the final address value as determined by the address parsing,
standardization, and matching process.

### Syntax

object.**OutputMatchedAddressFieldName**

### Elements

**object**

Required. The **GeocodePipe** object.

### DataType

Read-Write String

### Remarks

This property is optional and has no default value.

This field, OutputMatchedAddressField, is populated with the value
constructed from the address elements returned from the geocoding
engine, after the geocode operation is successful. The address element
values are delimited by a delimiter as specified by the following
registry key:

HKEY_CURRENT_USER\\Software\\Intergraph\\\<product\>\\\<version\>\\PreferenceSet\\GeocodeAddressDelimiter

The default value of the delimiter in the absence of the above registry
key is *space*.
