# OutputGeometryFieldName Property

### Description

The **OutputGeometryFieldName** property specifies the name of the
output recordset field containing the oriented point geometries.

### Syntax

object.**OutputGeometryFieldName**

### Elements

**object**

Required. The **CoordGeocodePipe** object.

### DataType

Read-Write String

### Remarks

The **OutputGeometryField** is populated with a Null value for each of
the following conditions:

- A null value is encountered for the First, Second, or Height
  coordinate. The height is honored and is required if the
  **InputHeightFieldName** property has been supplied. Otherwise, height
  is ignored.
- An error is encountered during the field population process of the
  pipe.
