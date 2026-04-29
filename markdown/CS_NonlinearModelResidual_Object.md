# NonlinearModelResidual Object

### Description

The **NonlinearModelResidual** object contains the residual statistics
for its owning **Observation** when a nonlinear model was used to
calculate the least squares transformation.

Read-only properties for the **NonlinearModelResidual** object contain
the following information:

- The residual data for the system 1 X, Y, and Z (if the model is
  3-dimensional) coordinates. These residuals for nonlinear models are
  computed as the differences between the coordinates of the original
  observation in system 1 and the observation from system 1 as adjusted
  by the calculation of the transformation.
- The system 1 residual norm, computed from the system 1 X, Y, and Z (if
  the model is 3-dimensional) residual data.
- Standardized system 1 residual data in X, Y, and Z (if the model is
  3-dimensional). These standardized residuals are defined as the system
  1 "regular" residuals divided by the standard deviation of those
  residuals.
- The standardized system 1 residual norm, computed from the
  standardized system 1 X, Y, and Z (if the model is 3-dimensional)
  residual data.
- The residual data for the system 2 X, Y, and Z (if the model is
  3-dimensional) coordinates. These residuals for nonlinear models are
  computed as the differences between the coordinates of the original
  observation in system 2 and the observation from system 2 as adjusted
  by the calculation of the transformation.
- The system 2 residual norm, computed from the system 2 X, Y, and Z (if
  the model is 3-dimensional) residual data.
- Standardized system 2 residual data in X, Y, and Z (if the model is
  3-dimensional). These standardized residuals are defined as the system
  2 "regular" residuals divided by the standard deviation of those
  residuals.
- The standardized system 2 residual norm, computed from the
  standardized system 2 X, Y, and Z (if the model is 3-dimensional)
  residual data.
- Residual data for the X, Y, and Z (if the model is 3-dimensional)
  coordinates computed as the differences between the coordinates of the
  original observation in system 2 and the transformed observation from
  system 1.
- The system 2 minus transformed system 1 residual norm, computed from
  the system 2 minus transformed system 1 X, Y, and Z (if the model is
  3-dimensional) residual data.

### Remarks

The **NoninearModelResidual** object is only available when the owning
**LeastSquares** object is defined to have a nonlinear model type
(**LeastSquares.IsLinear** returns *False*) and the
**LeastSquares.CalculateTransformation** method has been called.

With nonlinear models, the mathematical assumption is made that neither
system 1 nor system 2 observations are fixed, and thus, in the process
of calculating the transformation, adjustments to observations can be
performed on both system 1 and system 2 coordinates. Thus, residuals may
be measured with respect to these adjustments on both systems.

The residuals calculated for system 2 minus transformed system 1
coordinates have no statistical meaning for nonlinear models (they
ignore system 1 adjustments). However, as these are commonly desired,
they are provided by the **NoninearModelResidual** object.
