# AdjustedSystem1Z Property

### Description

The **AdjustedSystem1Z** property returns the Z coordinate of the system
1 observation point, as adjusted by the calculation of the
transformation.

### Syntax

object.**AdjustedSystem1Z**

### Elements

**object**

Required. The **Observation** object.

### DataType

Read-only Double

### Remarks

This property may only be accessed if the model type of the owning
**LeastSquares** object is nonlinear. Linear models hold system 1 points
fixed and therefore do not adjust them. Attempts to reference this
property when the model type of the owning **LeastSquares** object is
linear will produce an error.

This property cannot be accessed when the **LeastSquares** object has
been put into a state such that recalculation of the transformation is
required. Actions which can cause this need for recalculation of the
transformation include changing the **LeastSquares** object's
**ModelType**, **Degree**, **ConstraintsUsage**, or **WeightsUsage**
properties, adding a ne

w **Observation** to the **Observations** collection, deleting a control
point type **Observation**, changing the properties of an
**Observation** (except for **Name** or **Description**), or, while the
**ConstraintsUsage** property is *True*, adding or deleting a
**SingleParameterConstraint** in the **SingleParameterConstraints**
collection, or changing the properties of a
**SingleParameterConstraint**.
