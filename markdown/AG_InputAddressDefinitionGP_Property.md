# InputAddressDefinition Property

### Description

The **InputAddressDefinition** property specifies an
**AddressDefinition** object that conveys the structure of the
addresses.

### Syntax

object.**InputAddressDefinition**

### Elements

**object**

Required. The **GeocodePipe** object.

### DataType

Read-Write **AddressDefinition**

### Remarks

This property is required. The specified **AddressDefinition** should be
a valid address definition for the specified geocoding dataset.
Otherwise, a trappable runtime error will be raised.
