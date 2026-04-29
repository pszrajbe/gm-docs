# SpatialFilterOperator Property

### Description

The **SpatialFilterOperator** property specifies the spatial operator.
Along with the **UseGeometryMBR** property and the
**SpatialFilterGeometry** property, it specifies the spatial filtering
criteria for the spatial data.

### Syntax

object.**SpatialFilterOperator**

### Elements

**object**

Required. The **ApplySpatialFilterService** object.

### DataType

Read-Write Long

### Remarks

This property can take the following values:

- *gdbEntirelyContains* = 1 (Entirely Inside operator)
- *gdbTouches* = 3 (Overlap operator)
- *gdbIndexIntersect* = 5 (Coarse Overlap operator)
- *gdbContains* = 6 (Inside operator)

This property is required. Its default value is *gdbIndexIntersect*.
