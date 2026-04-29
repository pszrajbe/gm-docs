# OffsetDistance Property

### Description

The **OffsetDistance** property specifies the distance at which the
address location is to be offset from the street, on the side of the
street appropriate for the address parity. If this property is set to
zero, two houses opposite from one another are placed together in the
middle of the street.

### Syntax

object.**OffsetDistance**

### Elements

**object**

Required. The **GeocodePipe** object.

### DataType

Read-Write Double

### Remarks

Setting the **OffsetDistance** property is optional. The default value
is zero.

The unit of measure is the distance storage unit of the coordinate
system of the reference data. The **OffsetDistance** property is ignored
when the address contains an intersection or when rooftop geocoding.
