[]{#35aba0b3}

# System2Y (Observation) Property

### Description

The **System2Y** property defines the Y coordinate for the system 2
component of the observation point pair.

### Syntax

object.**System2Y**

### Elements

**object**

Required. The **Observation** object.

### DataType

Read-Write Double

### Remarks

Changing the value of the **System2Y** property will cause the
**LeastSquares** object to mark itself as needing to recalculate the
transformation. When the **LeastSquares** object is in this
need-to-calculate state, users cannot obtain statistics (such as
residual data) or transform points until the situation has been
rectified by (in this case) calling the
**LeastSquares.CalculateTransformation** method.
