# Is3d Property

### Description

The **Is3d** property identifies whether or not the chosen
**LeastSquares** model type is 3-dimensional.

### Syntax

object.**Is3d**

### Elements

**object**

Required. The **LeastSquares** object.

### DataType

Read-only Boolean

### Remarks

An attempt to access this property when the **LeastSquares** model type
is undefined will produce an error.

All **LeastSquares** model types which are not 3-dimensional are
2-dimensional.
