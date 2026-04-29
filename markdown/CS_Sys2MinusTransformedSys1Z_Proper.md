# Sys2MinusTransformedSys1Z Property

### Description

The **Sys2MinusTransformedSys1Z** property returns the Z coordinate
residual computed as the difference between the Z coordinate of the
original observation in system 2 and the Z coordinate of the transformed
observation from system 1. This Z coordinate residual is defined only
for 3-dimensional models. For 2-dimensional models, this property is
undefined.

### Syntax

object.**Sys2MinusTransformedSys1Z**

### Elements

**object**

Required. The **NonlinearModelResidual** object.

### DataType

Read-only Double

### Remarks

The residuals calculated for system 2 minus transformed system 1
coordinates have no statistical meaning for nonlinear models (they
ignore system 1 adjustments). However, as these are commonly desired,
they are provided by the **NoninearModelResidual** object.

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
