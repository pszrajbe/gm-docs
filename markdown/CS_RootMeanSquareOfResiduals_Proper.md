# RootMeanSquareOfResiduals Property

### Description

The **RootMeanSquareOfResiduals** property returns the root mean square
of the residuals for the control points used to calculate the
transformation. This is the square root of the sum of the residuals
squared divided by the number of control points. For two-dimensional
models, residuals in X and Y are used. For three-dimensional models,
residuals in X, Y, and Z are used. For linear models, residuals only
exist for system 2. For nonlinear models, residuals from both system 1
and system 2 are used.

### Syntax

object.**RootMeanSquareOfResiduals**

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
