# System2StdDeviationY Property

### Description

The **System2StdDeviationY** property defines a standard deviation value
for the observation's system 2 Y coordinate. This value may be used to
weight the system 2 observation for the purpose of calculating the least
squares transformation.

### Syntax

object.**System2StdDeviationY**

### Elements

**object**

Required. The **Observation** object.

### DataType

Read-Write Double

### Remarks

Changing the value of the **System2StdDeviationY** property will cause
the **LeastSquares** object to mark itself as needing to recalculate the
transformation. When the **LeastSquares** object is in this
need-to-calculate state, users cannot obtain statistics (such as
residual data) or transform points until the situation has been
rectified by (in this case) calling the
**LeastSquares.CalculateTransformation** method.
