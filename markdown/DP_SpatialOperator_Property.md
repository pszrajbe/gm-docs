# SpatialOperator Property

### Description

The **SpatialOperator** property specifies the operator to be used when
filtering the data. The input geometries will be tested with the spatial
filter using this operator.

Select the **Constant** button for a list of constant values and names.

### Syntax

object.**SpatialOperator**

### Elements

**object**

Required. The **SpatialFilterPipe** object.

### DataType

Read-Write long

### Remarks

This property should be set for filtering the data. The default
**SpatialOperator** is *gdbTouches* (3).
