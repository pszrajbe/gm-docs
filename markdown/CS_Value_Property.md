# Value Property

### Description

The **Value** property defines the value to which the particular least
squares transformation parameter (as identified by the
**TransformationParameterIndex** property) is being constrained.

### Syntax

object.**Value**

### Elements

**object**

Required. The **SingleParameterConstraint** object.

### DataType

Read-write Double

### Remarks

Changing the value of the **SingleParameterConstraint.Value** property
while the **LeastSquares.ConstraintsUsage** property is *True* will
cause the **LeastSquares** object to mark itself as needing to
recalculate the transformation. When the **LeastSquares** object is in
this need-to-calculate state, users cannot obtain statistics (such as
residual data) or transform points until the situation has been
rectified by (in this case) calling the
**LeastSquares.CalculateTransformation** method.
