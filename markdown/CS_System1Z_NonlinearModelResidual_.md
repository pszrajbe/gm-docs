[]{#4c71f601}

# System1Z (NonlinearModelResidual) Property

### Description

The **System1Z** property returns the system 1 Z coordinate residual.
The system 1 residuals for nonlinear models are computed as the
differences between the coordinates of the original observation in
system 1 and the observation from system 1 as adjusted by the
calculation of the transformation. This Z coordinate residual is defined
only for 3-dimensional models. For 2-dimensional models, this property
is undefined.

### Syntax

object.**System1Z**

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
**ModelType**, **Degree**,

**ConstraintsUsage**, or **WeightsUsage** properties, adding a new
**Observation** to the **Observations** collection, deleting a control
point type **Observation**, changing the properties of an
**Observation** (except for **Name** or **Description**), or, while the
**ConstraintsUsage** property is *True*, adding or deleting a
**SingleParameterConstraint** in the **SingleParameterConstraints**
collection, or changing the properties of a
**SingleParameterConstraint**.
