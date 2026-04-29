# IsLinear Property

### Description

The **IsLinear** property identifies whether or not the chosen
**LeastSquares** model type is linear. This linear versus nonlinear
status is important in selecting other objects and properties such as
the type of residuals associated with the observations.

### Syntax

object.**IsLinear**

### Elements

**object**

Required. The **LeastSquares** object.

### DataType

Read-only Boolean

### Remarks

An attempt to access this property when the **LeastSquares** model type
is undefined will produce an error.
