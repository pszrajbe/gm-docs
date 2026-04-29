[]{#8a2ea0fa}

# DeleteAll (Observations) Method

### Description

The **DeleteAll** method removes all objects from the collection and
obliterates any internal data storage formerly used by those objects.

### Syntax

object.**DeleteAll**

### Elements

**object**

Required. The **Observations** object.

### Remarks

Deleting all **Observation** objects from the **Observations**
collection will cause the owning **LeastSquares** object to mark itself
as needing to recalculate the transformation. When the **LeastSquares**
object is in this need-to-calculate state, users cannot obtain
statistics (such as residual data) or transform points until the
situation has been rectified. In the case of deleting all
**Observation** objects, a new, valid set of **Observations** must be
populated and the **LeastSquares.CalculateTransformation** method must
then be called.

Although it is possible to hold a reference on an **Observation** object
after its deletion, any attempt to usefully access the deleted object
will result in an error. At that point, release of the reference is the
only allowable operation.

Calling **DeleteAll** on a collection which already has a **Count** of
zero produces no error and does nothing.
