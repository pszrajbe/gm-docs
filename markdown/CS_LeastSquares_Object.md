# LeastSquares Object

### Description

The **LeastSquares** object uses least squares mathematics to perform
control-point-based registration between two sets of coordinate points.
This operation derives a transformation which may be used to transform
points between the two reference spaces defined by the two sets of
control points. This transformation may be considered to represent the
"best" set of parameters for a given functional relationship between the
two reference spaces.

The **LeastSquares** object also makes available certain statistics
derived from the transformation which it produces. These may be used to
evaluate the usefulness of the transformation.

The **LeastSquares** object persists the given control point pairs, as
well as check point pairs, the transformation parameters, and
appropriate statistics.

Methods for the **LeastSquares** object provide the following
capabilities:

- Calculate the transformation (after the control points and various
  properties have been suitably defined).
- Transform a single point or an array of points between the reference
  spaces defined by the system 1 and system 2 control points.
- Determine if a particular transformation defined in terms of point
  types and reference space identifiers is valid.
- Copy the **LeastSquares** object's definition into another existing
  **LeastSquares** object (this includes all observation, constraint,
  and statistical data).

Properties for the **LeastSquares** object define the following
information:

- The **Observations** collection object contained within the
  **LeastSquares** object. The member **Observation** objects contain
  the control or check point pairs and statistics which are kept
  per-observation.
- The **SingleParameterConstraints** collection object contained within
  the **LeastSquares** object. This collection allows users to constrain
  individual parameters of the transformation to specified values.
- The least squares model type used to calculate the transformation.
- The **LeastSquaresModelTypeStrings** collection which lists the
  available model types as ASCII strings.
- Name and description strings which may be used for informational
  purposes.
- The degree of the polynomial when a polynomial model type is used.
- The minimum number of control points which must be defined in order to
  calculate the transformation, given current property settings.
- The number of parameters in the transformation.
- The transformation parameters.
- Boolean flags indicating if the chosen model type is 3-dimensional and
  if it is linear.
- How standard deviation values for the control points are used in the
  transformation calculation.
- Whether or not to constrain the transformation solution using the
  contents of the **SingleParameterConstraints** collection.
- Whether or not to apply the residual smoothing technique during point
  transformations.
- The exponent to use when the residual smoothing algorithm is applied.
- The input and output point types and reference space identification
  numbers which will be used for point transformations.
- The transformation expressed as a 4x4 homogeneous matrix.
- Whether the transformation expressed as a 4x4 homogeneous matrix is
  intended for a right-handed or left-handed system.
- Covariance matrices which represent statistics regarding
  transformation parameters, residuals, and adjusted observations .
- The size of a row or column in the covariance matrices.
- Overall statistics such as degrees of freedom, variance factor, and
  root mean square of residuals.

### Remarks

A **LeastSquares** object may be created as a stand-alone object or it
may be created as a member of the **Links** collection within an
**AltCoordSystemPath** object, using the **Links.Add** method and
specifying the link type *cstlLeastSquares*. Typically, to persist a
**LeastSquares** object, it should be created using the **Links.Add**
approach, so that its persistence can be organized within the
persistence of the other coordinate systems related objects.
