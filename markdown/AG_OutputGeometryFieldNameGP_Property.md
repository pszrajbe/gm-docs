# OutputGeometryFieldName Property

### Description

The **OutputGeometryFieldName** property is used to get or to set the
name of the field created in the output recordset that contains the
point geometry that represents the geocoded address. In the case of
centerline geocoding, the output geometry is offset from the centerline
by the amount specified by the **OffsetDistance** property.

### Syntax

object.**OutputGeometryFieldName**

### Elements

**object**

Required. The **GeocodePipe** object.

### DataType

Read-Write String

### Remarks

This property is optional and has no default value.

If not populated, no output geometry field is generated. If populated,
the field is an **OrientedPointGeometry** for successful matches, and a
Null for unsuccessful matches.
