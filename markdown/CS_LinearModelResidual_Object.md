# LinearModelResidual Object

### Description

The **LinearModelResidual** object contains the residual statistics for
its owning **Observation** when a linear model was used to calculate the
least squares transformation.

Read-only properties for the **LinearModelResidual** object contain the
following information:

- The residual data for the X, Y, and Z (if the model is 3-dimensional)
  coordinates. Residuals for linear models are computed as the
  differences between the coordinates of the original observation in
  system 2 and the transformed observation from system 1.
- The residual norm, computed from the X, Y, and Z (if the model is
  3-dimensional) residual data.
- Standardized residual data in X, Y, and Z (if the model is
  3-dimensional). Standardized residuals are defined as \"regular\"
  residuals divided by the standard deviation of those residuals.
- The standardized residual norm, computed from the standardized X, Y,
  and Z (if the model is 3-dimensional) residual data.

### Remarks

The **LinearModelResidual** object is only available when the owning
**LeastSquares** object is defined to have a linear model type
(**LeastSquares.IsLinear** returns *True*) and the
**LeastSquares.CalculateTransformation** method has been called.

With linear models, the mathematical assumption is made that system 1
observations are fixed, and thus, in the process of calculating the
transformation, adjustment to observations can only be performed on
system 2 coordinates. Thus, residuals are measured with respect to
system 2 observations.
