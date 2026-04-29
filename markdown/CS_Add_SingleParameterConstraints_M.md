[]{#bad805f6}

# Add (SingleParameterConstraints) Method

### Description

The **Add** method creates a new **SingleParameterConstraint** object,
adds it to the collection, and returns it to the caller. This new
**SingleParameterConstraint** is essentially empty, with its
Transformation Parameter Index and Value both set to zero.

### Syntax

object.**Add**

### Elements

**object**

Required. The **SingleParameterContraints** object.

### Return Value

***DataType:*** SingleParameterConstraint Object\
***Description***: The new **SingleParameterConstraint** object which
has been added to the collection

### Remarks

Adding a new **SingleParameterConstraint** to the
**SingleParameterConstraints** collection will cause the owning
**LeastSquares** object to mark itself as needing to recalculate the
transformation if the **ConstraintsUsage** property of the
**LeastSquares** object is set to True. When the **LeastSquares** object
is in this need-to-calculate state, users cannot obtain statistics (such
as residual data) or transform points until the situation has been
rectified by (in this case) filling out the properties of the new
**SingleParameterConstraint** and calling the
**LeastSquares.CalculateTransformation** method.

The **SingleParameterConstraints** collection may not have a **Count**
greater than or equal to the **NumberTransformationParameters** of the
owning **LeastSquares** object.
