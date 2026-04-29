[]{#3f90bc1c}

# DeleteAll (SingleParameterConstraints) Method

### Description

The **DeleteAll** method removes all objects from the collection and
obliterates any internal data storage formerly used by those objects.

### Syntax

object.**DeleteAll()**

### Elements

**object**

Required. The **SingleParameterConstraints** object.

### Remarks

Deleting all **SingleParameterConstraint** objects from the
**SingleParameterConstraints** collection will cause the owning
**LeastSquares** object to mark itself as needing to recalculate the
transformation if the **ConstraintsUsage** property of the
**LeastSquares** object is set to *True*. When the **LeastSquares**
object is in this need-to-calculate state, users cannot obtain
statistics (such as residual data) or transform points until the
situation has been rectified. In the case of deleting all
**SingleParameterConstraint** objects with
**LeastSquares.ConstraintsUsage** set to *True*, either the
**LeastSquares.ConstraintsUsage** property must be set to *False* or a
valid set of **SingleParameterConstraints** must be populated. In either
case, the **LeastSquares.CalculateTransformation** method must then be
called.

Although it is possible to hold a reference on a
**SingleParameterConstraint** object after its deletion, any attempt to
usefully access the deleted object will result in an error. At that
point, release of the reference is the only allowable operation.

Calling **DeleteAll** on a collection which already has a **Count** of
zero produces no error and does nothing.
