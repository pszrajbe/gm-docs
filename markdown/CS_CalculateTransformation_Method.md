# CalculateTransformation Method

### Description

The **CalculateTransformation** method validates the current
configuration and then applies least squares mathematics as specified to
produce a transformation between system 1 and system 2, using the
control-point type **Observations**. Statistics regarding the
transformation are also calculated. The transformation parameters and
statistics are stored internally and may be obtained by various other
object properties. The elements of the configuration which are validated
include **ModelType**, **Degree** (for polynomial type models),
**Observations.ControlPointCount**, **WeightsUsage**, and, if
constraints are being used, the **SingleParameterConstraints.Count** and
the **TransformationParameterIndex** values of those constraints.

### Syntax

object.**CalculateTransformation()**

### Elements

**object**

Required. The **LeastSquares** object.

### Remarks

The transformation cannot be calculated if the
**LeastSquares.ModelTypeVal** property is set to the value
*cslsmUndefined* (this is equivalent to the
**LeastSquares.ModelTypeStr** property having the value "Undefined").

The **LeastSquares.Degree** property must be greater than zero for the
polynomial model types. The **LeastSquares.ModelTypeVal** values for
these models are: *cslsmLinear2Dim2ndDegPolynomial*,
*cslsmLinear2DimNDegPolynomial*,
*cslsmLinear2DimNDegConformalPolynomial*, *cslsm2DimNDegPolynomial*,
*cslsm2DimNDegConformalPolynomial*, *cslsmLinear3DimNDegPolynomial*, and
*cslsm3DimNDegPolynomial*.

The minimum number of control points needed may be determined from the
**LeastSquares.NumberControlPointsNeeded** property. Note that this
property is dependent upon the **ModelType** and **Degree** (where
appropriate) settings.

The **LeastSquares.WeightsUsage** property must not include weighting of
system 1 (either the *cslswSystem1Only* or *cslswSystem1AndSystem2*
value) if the **LeastSquares.IsLinear** property (which is based upon
**ModelType**) is *True*.

If the **LeastSquares.ConstraintsUsage** property is *True*, then the
**SingleParameterConstraints.Count** must be less than the
**LeastSquares.NumberTransformationParameters** property, and the
**TransformationParameterIndex** property of each
**SingleParameterConstraint** in the collection must be greater than or
equal to zero and less than the
**LeastSquares.NumberTransformationParameters** property.

When the **CalculateTransformation** method detects a rank-deficient
solution, it returns the particular error with the hex error number
80070057 (hresult = E_INVALIDARG) and the error description "The least
squares solution is rank deficient. You may want to either add more
control points or use different control points and recalculate the
transformation." This situation may usually be geometrically interpreted
as control points which are so close as to appear identical in terms of
the solution, points which are colinear and thus cannot influence the
solution, etc. If it is possible in this situation, more control points
should be obtained, having different values from those currently used.
