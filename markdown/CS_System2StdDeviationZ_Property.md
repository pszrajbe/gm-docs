# System2StdDeviationZ Property

### Description

The **System2StdDeviationZ** property defines a standard deviation value
for the observation's system 2 Z coordinate. This value may be used to
weight the system 2 observation for the purpose of calculating the least
squares transformation. A standard deviation value for the observation's
system 2 Z coordinate is only used for 3-dimensional transformation
models. For 2-dimensional models, this property will not be used.

### Syntax

object.**System2StdDeviationZ**

### Elements

**object**

Required. The **Observation** object.

### DataType

Read-Write Double

### Remarks

Changing the value of the **System2StdDeviationZ** property will cause
the **LeastSquares** object to mark itself as needing to recalculate the
transformation. When the **LeastSquares** object is in this
need-to-calculate state, users cannot obtain statistics (such as
residual data) or transform points until the situation has been
rectified by (in this case) calling the
**LeastSquares.CalculateTransformation** method.
