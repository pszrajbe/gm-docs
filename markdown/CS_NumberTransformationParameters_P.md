# NumberTransformationParameters Property

### Description

The **NumberTransformationParameters** property returns the number of
parameters in the transformation, given current property settings. This
number is provided regardless of whether or not the transformation has
actually been calculated.

### Syntax

object.**NumberTransformationParameters**

### Elements

**object**

Required. The **LeastSquares** object.

### DataType

Read-only Long

### Remarks

The value of the **NumberTransformationParameters** property is
determined by the model type (either the **ModelTypeStr** or
**ModelTypeVal** property) and, for polynomial models, the **Degree**
property.

An attempt to access this property when the **LeastSquares** model type
is undefined will produce an error.
