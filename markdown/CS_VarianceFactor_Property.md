# VarianceFactor Property

### Description

The **VarianceFactor** property returns the variance factor statistic,
which is a single number giving a measure of the overall accuracy of the
adjusted data. The variance factor is the sum of the weighted residuals
squared (for all control points) divided by the degrees of freedom. For
under or fully determined systems (where the degrees of freedom is
negative or zero) the variance factor is defined to be zero. The
variance factor is inversely proportional to the weighting of control
points (which may reflect observed errors in specific locations). It is
directly proportional to overall systemic errors (such as an
inappropriate choice of model) and gross blunders (such as a poorly
specified control point value).

### Syntax

object.**VarianceFactor**

### Elements

**object**

Required. The **LeastSquares** object.

### DataType

Read-only Double

### Remarks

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
