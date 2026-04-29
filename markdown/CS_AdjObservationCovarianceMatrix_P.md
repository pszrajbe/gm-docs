# AdjObservationCovarianceMatrix Property

### Description

The **AdjObservationCovarianceMatrix** property returns a covariance
matrix of the adjusted control point observations. This is a square
matrix of dimension **LeastSquares.ObservationMatrixSize** by
**LeastSquares.ObservationMatrixSize**. The matrix is returned as a
one-dimensional array of doubles, where the matrix is laid out in
row-major order.

### Syntax

object.**AdjObservationCovarianceMatrix**

### Elements

**object**

Required. The **LeastSquares** object.

### DataType

Read-only Variant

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

This property's array implementation is an exception to OLE Automation
rules that can cause problems in certain cases for Automation
programming hosts. In VB, for example, if a **LeastSquares** object is
strong-typed ("Dim VariableName As LeastSquares"), then an attempt to
access the **AdjObservationCovarianceMatrix** property with this
variable will not compile. This can be worked around in VB by declaring
the variable "As Object" (weak-typed) or by using a temporary weak-typed
variable.
