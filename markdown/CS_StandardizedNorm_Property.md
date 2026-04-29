# StandardizedNorm Property

### Description

The **StandardizedNorm** property returns the standardized residual
norm, computed from the standardized residuals in X, Y, and Z (if the
model is 3-dimensional). Standardized residuals are defined as "regular"
residuals divided by the standard deviation of those residuals. These
"regular" residuals are computed as the differences between the
coordinates of the original observation in system 2 and the transformed
observation from system 1.

### Syntax

object.**StandardizedNorm**

### Elements

**object**

Required. The **LinearModelResidual** object.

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
