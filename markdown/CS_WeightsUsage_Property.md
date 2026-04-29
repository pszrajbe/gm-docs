# WeightsUsage Property

### Description

The **WeightsUsage** property controls how the standard deviation values
for control point observations will be used as weights in the
calculation of the transformation. For nonlinear models, standard
deviations may be used to weight both system 1 and system 2
observations. For linear models, only system 2 observations may be
weighted. When used, weights are calculated as the reciprocals of the
squares of standard deviation values.

Select the **Constant** button for a list of constant values and names.

### Syntax

object.**WeightsUsage**

### Elements

**object**

Required. The **LeastSquares** object.

### DataType

Read-Write Constant

### Remarks

Changing the value of the **WeightsUsage** property will cause the
**LeastSquares** object to mark itself as needing to recalculate the
transformation. When the **LeastSquares** object is in this
need-to-calculate state, users cannot obtain statistics (such as
residual data) or transform points until the situation has been
rectified by (in this case) calling the
**LeastSquares.CalculateTransformation** method.

Standard deviation values for system 1 cannot be used to weight system 1
observations when the model type is linear. An attempt to specify
weighting of system 1 observations with a linear model type will produce
an error.

If the model type is undefined, any weights usage option may be
selected. However, the option will be validated at the time the
**LeastSquares.CalculateTransformation** method is called (the model
type must be defined then).
