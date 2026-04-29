# PrimaryGeometryFlag Property

### Description

The **PrimaryGeometryFlag** property indicates whether the geometry
field is the primary geometry for the feature. If this property is
**True**, the geometry field is the primary geometry for the feature.

### Syntax

object.**PrimaryGeometryFlag**

### Elements

**object**

Required. The **FieldProperty** object.

### DataType

Read-write Boolean

### Remarks

Only one field can be the primary geometry field. If more than one field
is designated as a primary geometry field, an error results when setting
the metadata. The field type must be *gdbSpatial* to be the primary
geometry.
