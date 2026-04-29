# SplittingObject Property

### Description

The **SplittingObject** property specifies the geometry or feature that
defines the geometry that splits features.

### Syntax

object.**SplittingObject**

### Elements

**object**

Required. The **CustomSplitFeatureAdvisor** object.

### DataType

Read-Only Object

### Remarks

The controlling object must set the value of this property before
invoking the operation. The type of this property depends on how the
user defines the split geometry, as follows:

- Geometry - If the user digitizes the split geometry or selects an
  existing feature as the split geometry.\
- GMCollection of GeometryObjects - If the user selects multiple
  existing features as the split geometries.\
- RecordsetObject - If the user fence-selects a group of existing
  features as the split geometries.
