# SpatialFilterGeometry Property

### Description

The **SpatialFilterGeometry** property specifies the filter geometry.
Along with the **UseGeometryMBR** property and the
**SpatialFilterOperator** property, it specifies the spatial filtering
criteria for the spatial data.

### Syntax

object.**SpatialFilterGeometry**

### Elements

**object**

Required. The **ApplySpatialFilterService** object.

### DataType

Read-Write Variant

### Remarks

If the **Execute** method is called before specifying the
**SpatialFilterGeometry** property, or if the value of
**SpatialFilterGeometry** is set to Null, any existing spatial filter is
removed from the GeoWorkspace.
