# DegreesOfFreedom Property

### Description

The **DegreesOfFreedom** property returns a statistic regarding the
calculated transformation which is a measure of the redundancy of the
transformation solution. For a transformation which is not
rank-deficient, the **DegreesOfFreedom** may be defined as the dimension
of the model (2 or 3) multiplied by the difference between the number of
control points used and the minimum number of control points required by
the model. For a rank-deficient transformation, the **DegreesOfFreedom**
will be modified by the amount of the deficiency.

### Syntax

object.**DegreesOfFreedom**

### Elements

**object**

Required. The **LeastSquares** object.

### DataType

Read-only Long

### Remarks

The dimension of the transformation model may be determined by the
**Is3d** property. The minimum number of control points required is
returned by the **NumberControlPointsNeeded** property. Rank deficiency
is reported as an exception by the **CalculateTransformation** method,
and may usually be geometrically interpreted as control points which are
so close as to appear identical in terms of the solution, points which
are colinear and thus cannot influence the solution, etc.

This property cannot be accessed when the **LeastSquares** object has
been put into a state such that recalculation of the transformation is
required. Actions which can cause this need for recalculation of the
transformation include changing the **LeastSquares** object's
**ModelType**, **Degree**, **ConstraintsUsage**, or **WeightsUsage**
properties, adding a new **Observation** to the **Observations**
collection, deleting a control point type **Observation**, changing the
properties of an **Observation** (except for **Name** or
**Description**), or, while the **ConstraintsUsage** property is *True*,
adding or deleting a **SingleParameterConstraint** in the
**SingleParameterConstraints** collection, or changing the properties of
a **SingleParameterConstraint**.
