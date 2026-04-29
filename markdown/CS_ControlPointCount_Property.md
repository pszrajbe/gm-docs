# ControlPointCount Property

### Description

The **ControlPointCount** property returns the count of **Observation**
objects in the collection which are control points.

### Syntax

object.**ControlPointCount**

### Elements

**object**

Required. The **Observations** object.

### DataType

Read-only Long

### Remarks

An **Observation** object is a control point if its **Type** property
has the value *cslsoControlPoint*.

Control points are used by the owning **LeastSquares** object to
calculate the transformation.
