# OutputGeometryFieldName Property

### Description

The **OutputGeometryFieldName** property specifies the name of the
output field containing the derived geometry. The field is of type
*gdbSpatial*, and its subtype is *gdbLinear* or *gdbPoint*, depending on
the value for the **EventType** property. It is a read-only field.

### Syntax

object.**OutputGeometryFieldName**

### Elements

**object**

Required. The **LRSDynamicSegmentationPipe** object.

### DataType

Read/Write String

### Remarks

The output geometry is derived from the LRS features. Null values will
be present for input values that generated an error.
