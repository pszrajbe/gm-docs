# System2StandardizedZ Property

### Description

The **System2StandardizedZ** property returns the system 2 standardized
Z coordinate residual. Standardized system 2 residuals are defined as
"regular" system 2 residuals divided by the standard deviation of those
residuals. These "regular" system 2 residuals are computed as the
differences between the coordinates of the original observation in
system 2 and the observation from system 2 as adjusted by the
calculation of the transformation. A system 2 standardized Z coordinate
residual is defined only for 3-dimensional transformation models. For
2-dimensional models, this property will return zero.

### Syntax

object.**System2StandardizedZ**

### Elements

**object**

Required. The **NonlinearModelResidual** object.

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
