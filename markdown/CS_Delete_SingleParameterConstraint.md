[]{#90924c54}

# Delete (SingleParameterConstraints) Method

### Description

The **Delete** method removes a specified **SingleParameterConstraint**
object from the collection and obliterates its internal data storage.

### Syntax

object.**Delete(*Index*)**

### Elements

**object**

Required. The **SingleParameterConstraints** object.

**Index**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Long\
***Description:*** The index in the collection of the
**SingleParameterConstraint** object to delete.

### Remarks

Indices in the **SingleParameterConstraints** collection begin with the
value 1. These indices are different from and should not be confused
with the indices into the transformation parameters array which are held
by individual **SingleParameterConstraint** objects.

An attempt to delete with an invalid (out-of-range) index will produce
an error.

Deleting a **SingleParameterConstraint** from the
**SingleParameterConstraints** collection will cause the owning
**LeastSquares** object to mark itself as needing to recalculate the
transformation if the **ConstraintsUsage** property of the
**LeastSquares** object is set to True. When the **LeastSquares** object
is in this need-to-calculate state, users cannot obtain statistics (such
as residual data) or transform points until the situation has been
rectified by (in this case) calling the
**LeastSquares.CalculateTransformation** method.

Although it is possible to hold a reference on a
**SingleParameterConstraint** object after its deletion, any attempt to
usefully access the deleted object will result in an error. At that
point, release of the reference is the only allowable operation.
