# PrimaryGeometryFieldName Property

### Description

The **PrimaryGeometryFieldName** property sets or gets the name of the
field designated as the primary geometry field. If a primary geometry
field is not designated, the first geometry-type field is used.

The referenced field must be a spatial geometry field; otherwise, an
error results.

### Syntax

object.**PrimaryGeometryFieldName**

### Elements

**object**

Required. The **TableProperty** object.

### DataType

Read-write String

### Remarks

The field is the primary geometry field when its corresponding
**FieldProperty** object\'s **PrimaryGeometryFlag** property is
**True**.
