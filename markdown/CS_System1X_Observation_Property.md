[]{#e08b2807}

# System1X (Observation) Property

### Description

The **System1X** property defines the X coordinate for the system 1
component of the observation point pair.

### Syntax

object.**System1X**

### Elements

**object**

Required. The **Observation** object.

### DataType

Read-Write Double

### Remarks

Changing the value of the **System1X** property will cause the
**LeastSquares** object to mark itself as needing to recalculate the
transformation. When the **LeastSquares** object is in this
need-to-calculate state, users cannot obtain statistics (such as
residual data) or transform points until the situation has been
rectified by (in this case) calling the
**LeastSquares.CalculateTransformation** method.
