[]{#acea87a3}

# Type Property

### Description

The **Type** property defines whether the observation point pair
represents a control point pair, which is used by the owning
**LeastSquares** object to calculate the transformation, or a check
point pair, which may be used to validate the transformation by the
statistics regarding the point pair.

Select the **Constant** button for a list of constant values and names.

### Syntax

object.**Type**

### Elements

**object**

Required. The **Observation** object.

### DataType

Read-Write Constant

### Remarks

Changing the value of the **Type** property will cause the
**LeastSquares** object to mark itself as needing to recalculate the
transformation. When the **LeastSquares** object is in this
need-to-calculate state, users cannot obtain statistics (such as
residual data) or transform points until the situation has been
rectified by (in this case) calling the
**LeastSquares.CalculateTransformation** method.

Changing the observation from *cslsoControlPoint* to *cslsoCheckPoint*
type will reduce the number of control points available for calculation
of the transformation, possibly requiring the addition of one or more
control points in order to have the number required by the given
transformation model.
