# NumberControlPointsNeeded Property

### Description

The **NumberControlPointsNeeded** property returns the minimum number of
control points which must be defined in order to calculate the
transformation, given current property settings.

### Syntax

object.**NumberControlPointsNeeded**

### Elements

**object**

Required. The **LeastSquares** object.

### DataType

Read-only Long

### Remarks

The value of the **NumberControlPointsNeeded** property is determined by
the model type (either the **ModelTypeStr** or **ModelTypeVal**
property) and, for polynomial models, the **Degree** property.

An attempt to access this property when the **LeastSquares** model type
is undefined will produce an error.
