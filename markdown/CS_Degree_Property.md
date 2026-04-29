# Degree Property

### Description

The **Degree** property defines the degree of the polynomial used when
the model type has been set to one of the polynomial models.

### Syntax

object.**Degree**

### Elements

**object**

Required. The **LeastSquares** object.

### DataType

Read-Write Long

### Remarks

The **Degree** property may be set for any of the following models, as
defined by enumerated type values: *cslsmLinear2DimNDegPolynomial*,
*cslsmLinear2DimNDegConformalPolynomial*, *cslsm2DimNDegPolynomial*,
*cslsm2DimNDegConformalPolynomial*, *cslsmLinear3DimNDegPolynomial*, and
*cslsm3DimNDegPolynomial*. Additionally, for the
*cslsmLinear2Dim2ndDegPolynomial* model, the property will always return
the value 2 (which is preset and cannot be reset or changed). Attempts
to access the property when any other model type has been set will
produce an error.

When setting the **Degree** property, the value must be greater than
zero.

Changing the **Degree** property will affect the
**NumberControlPointsNeeded** property. Thus, for example, increasing
the value of the **Degree** property may cause a need for more control
points in order to calculate the transformation with the new, higher
**Degree** value.

Changing the value of the **Degree** property will cause the
**LeastSquares** object to mark itself as needing to recalculate the
transformation. When the **LeastSquares** object is in this
need-to-calculate state, users cannot obtain statistics (such as
residual data) or transform points until the situation has been
rectified by (in this case) calling the
**LeastSquares.CalculateTransformation** method.
