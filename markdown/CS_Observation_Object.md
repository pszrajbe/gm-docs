# Observation Object

### Description

The **Observation** object contains information about one pair of
coordinate points used by the owning **LeastSquares** object to
calculate or validate a transformation using a collection of such point
pairs.

Properties for the **Observation** object define the following
information:

- A name string which may be used to identify the **Observation** within
  its owning collection.
- A description string which may be used for informational purposes.
- The X, Y, and Z coordinate information for the point in system 1.
- The corresponding X, Y, and Z coordinate information for the point in
  system 2.
- Standard deviations for the system 1 coordinates, if the model type of
  the owning **LeastSquares** object is nonlinear.
- Standard deviations for the system 2 coordinates.
- X, Y, and Z coordinate information for the system 1 point, as adjusted
  by the calculation of the transformation, if the model type of the
  owning **LeastSquares** object is nonlinear.
- X, Y, and Z coordinate information for the system 2 point, as adjusted
  by the calculation of the transformation.
- Whether the pair of points represents a control point pair, which is
  used by the owning **LeastSquares** object to calculate the
  transformation, or a check point pair, which may be used to validate
  the transformation by the statistics regarding the point pair.
- The **LinearModelResidual** object which contains residual information
  for the **Observation** if the model type of the owning
  **LeastSquares** object is linear.
- The **NonlinearModelResidual** object which contains residual
  information for the **Observation** if the model type of the owning
  **LeastSquares** object is nonlinear.

### Remarks
