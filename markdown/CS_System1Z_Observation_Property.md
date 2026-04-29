[]{#9e9844c9}

# System1Z (Observation) Property

### Description

The **System1Z** property defines the Z coordinate for the system 1
component of the observation point pair. The system 1 Z coordinate is
only used for 3-dimensional transformation models. For 2-dimensional
models, this property will not be used.

### Syntax

object.**System1Z**

### Elements

**object**

Required. The **Observation** object.

### DataType

Read-Write Double

### Remarks

Changing the value of the **System1Z** property will cause the
**LeastSquares** object to mark itself as needing to recalculate the
transformation. When the **LeastSquares** object is in this
need-to-calculate state, users cannot obtain statistics (such as
residual data) or transform points until the situation has been
rectified by (in this case) calling the
**LeastSquares.CalculateTransformation** method.
