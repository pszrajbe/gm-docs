[]{#5a522478}

# ModelTypeVal (LeastSquares) Property

### Description

The **ModelTypeVal** property defines the model type which the
**LeastSquares** object uses to calculate its transformation. The model
type is defined using a constant value from the
**LeastSquaresModelConstants** enumeration.

Select the **Constant** button for a list of constant values and names.

### Syntax

object.**ModelTypeVal**

### Elements

**object**

Required. The **LeastSquares** object.

### DataType

Read-write Constant

### Remarks

The model type of a **LeastSquares** object may be defined using either
a constant value from the **LeastSquaresModelConstants** enumeration or
a string from the **LeastSquares.LeastSquaresModelTypeStrings**
collection.

Changing the value of the **ModelTypeVal** property will cause the
**LeastSquares** object to mark itself as needing to recalculate the
transformation. When the **LeastSquares** object is in this
need-to-calculate state, users cannot obtain statistics (such as
residual data) or transform points until the situation has been
rectified by (in this case) calling the
**LeastSquares.CalculateTransformation** method.

Note that changing the model type may have other affects such as
changing the minimum number of control points needed or introducing the
need to set the **Degree** property, for example.
