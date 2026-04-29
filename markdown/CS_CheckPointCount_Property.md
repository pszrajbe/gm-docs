# CheckPointCount Property

### Description

The **CheckPointCount** property returns the count of **Observation**
objects in the collection which are check points.

### Syntax

object.**CheckPointCount**

### Elements

**object**

Required. The **Observations** object.

### DataType

Read-only Long

### Remarks

An **Observation** object is a check point if its **Type** property has
the value *cslsoCheckPoint*.

Check points are not used by the owning **LeastSquares** object to
calculate the transformation. They exist in order to validate the
transformation, using their statistics (such as residuals).
