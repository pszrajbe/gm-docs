# ConstraintsUsage Property

### Description

The **ConstraintsUsage** property is a Boolean property which controls
whether or not the calculation of the transformation will constrain the
transformation solution using the contents of the
**SingleParameterConstraints** collection.

### Syntax

object.**ConstraintsUsage**

### Elements

**object**

Required. The **LeastSquares** object.

### DataType

Read-Write Boolean

### Remarks

Changing the value of this property when the contained
**SingleParameterConstraints** collection is not empty will cause the
**LeastSquares** object to mark itself as needing to recalculate the
transformation. When the **LeastSquares** object is in this
need-to-calculate state, users cannot obtain statistics (such as
residual data) or transform points until the situation has been
rectified by (in this case) calling the
**LeastSquares.CalculateTransformation** method.
