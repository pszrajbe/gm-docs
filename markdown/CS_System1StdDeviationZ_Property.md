# System1StdDeviationZ Property

### Description

The **System1StdDeviationZ** property defines a standard deviation value
for the observation's system 1 Z coordinate. This value may be used to
weight the system 1 observation for the purpose of calculating the least
squares transformation. Setting a standard deviation for a system 1 Z
coordinate and using it to weight the system 1 observation is only
allowed for nonlinear transformation models. Linear models hold all
system 1 observations fixed, assuming no variances for them and making
no adjustments on them. A standard deviation value for the observation's
system 1 Z coordinate is only used for 3-dimensional transformation
models. For 2-dimensional models, this property will not be used.

### Syntax

object.**System1StdDeviationZ**

### Elements

**object**

Required. The **Observation** object.

### DataType

Read-Write Double

### Remarks

An attempt to set this property with a linear model type will produce an
error. The property may be set when the model type is undefined, but if
the model type is subsequently set to a linear model, the value will be
ignored.

Changing the value of the **System1StdDeviationZ** property will cause
the **LeastSquares** object to mark itself as needing to recalculate the
transformation. When the **LeastSquares** object is in this
need-to-calculate state, users cannot obtain statistics (such as
residual data) or transform points until the situation has been
rectified by (in this case) calling the
**LeastSquares.CalculateTransformation** method.
