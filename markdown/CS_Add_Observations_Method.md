[]{#d8d33868}

# Add (Observations) Method

### Description

The **Add** method creates a new **Observation** object, adds it to the
collection, and returns it to the caller. This new **Observation** is
essentially empty, having no name or description, and its coordinate
values for both System 1 and System 2 are all set to zero.

### Syntax

object.**Add()**

### Elements

**object**

Required. The **Observations** object.

### Return Value

***DataType:*** Observation Object\
***Description***: The new **Observation** object which has been added
to the collection

### Remarks

Adding a new **Observation** to the **Observations** collection will
cause the owning **LeastSquares** object to mark itself as needing to
recalculate the transformation. When the **LeastSquares** object is in
this need-to-calculate state, users cannot obtain statistics (such as
residual data) or transform points until the situation has been
rectified by (in this case) filling out the properties of the new
**Observation** and calling the **LeastSquares.CalculateTransformation**
method.
