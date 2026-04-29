[]{#c39d22d6}

# Delete (Observations) Method

### Description

The **Delete** method removes a specified **Observation** object from
the collection and obliterates its internal data storage.

### Syntax

object.**Delete(*Index*)**

### Elements

**object**

Required. The **Observations** object.

**Index**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Variant\
***Description:*** The index in the collection of the **Observation**
object to delete. This variant argument may contain either the name
string or the integer index number for the **Observation** object to
delete.

### Remarks

Numeric indices in the **Observations** collection begin with the value
1.

An attempt to delete with an invalid (out-of-range) index will produce
an error.

If more than one **Observation** in the collection have been given the
same name and the variant index argument contains a name string, the
first such **Observation** found in the collection will be the one which
is deleted.

Deleting an **Observation** from the **Observations** collection will
cause the owning **LeastSquares** object to mark itself as needing to
recalculate the transformation if the **Observation** in question had
the value *cslsoControlPoint* for its **Type** property. When the
**LeastSquares** object is in this need-to-calculate state, users cannot
obtain statistics (such as residual data) or transform points until the
situation has been rectified by (in this case) calling the
**LeastSquares.CalculateTransformation** method.

Although it is possible to hold a reference on an **Observation** object
after its deletion, any attempt to usefully access the deleted object
will result in an error. At that point, release of the reference is the
only allowable operation.
