# TransformationParameterIndex Property

### Description

The **TransformationParameterIndex** property defines which parameter of
the least squares transformation is being constrained by the
**SingleParameterConstraint** object. The parameter is specified by a
zero-based index into the array returned by the
**LeastSquares.TransformationParameters** property. Thus, the value of
this index must be greater than or equal to zero and less than the
**LeastSquares.NumberTransformationParameters** property.

### Syntax

object.**TransformationParameterIndex**

### Elements

**object**

Required. The **SingleParameterConstraint** object.

### DataType

Read-write Long

### Remarks

If the model type is unknown, this property may be set to any value
greater than or equal to zero. However, the transformation parameter
index will be validated at the time the
**LeastSquares.CalculateTransformation** method is called (the model
type must be defined then, so the number of transformation parameters
will be known).

Changing the value of the
**SingleParameterConstraint.TransformationParameterIndex** property
while the **LeastSquares.ConstraintsUsage** property is *True* will
cause the **LeastSquares** object to mark itself as needing to
recalculate the transformation. When the **LeastSquares** object is in
this need-to-calculate state, users cannot obtain statistics (such as
residual data) or transform points until the situation has been
rectified by (in this case) calling the
**LeastSquares.CalculateTransformation** method.
