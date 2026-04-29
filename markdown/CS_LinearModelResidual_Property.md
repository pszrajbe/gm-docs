# LinearModelResidual Property

### Description

The **LinearModelResidual** property returns the **LinearModelResidual**
object which contains residual information for the **Observation** if
the model type of the owning **LeastSquares** object is linear.

### Syntax

object.**LinearModelResidual**

### Elements

**object**

Required. The **Observation** object.

### DataType

Read-only **LinearModelResidual** Object

### Remarks

An attempt to access this property when the **LeastSquares** model type
is undefined or nonlinear will produce an error.

The **IsLinear** property of the owning **LeastSquares** object may be
used to determine if it is linear.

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
