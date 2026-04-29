# LeastSquaresWeightsUsage Constants

### Description

The **LeastSquaresWeightsUsageConstants** enumeration is used with the
**LeastSquares.WeightsUsage** property as the list of options available
for specifying the weighting of control point type observations for the
calculation of the least squares transformation.

### Remarks

Weights are computed internally as the reciprocal squares of an
observation's standard deviations. Thus, if a specific point is to be
heavily weighted, then small numerical values should be given for its
standard deviations.

**Constant Value Meaning**

*cslswNone* 0 The standard deviations for both System 1 and System 2 for
all observations will be ignored. Internally, weights for all
observations will be uniformly set to 1.0 to achieve the effect of not
giving special weighting to any particular observation.

***cslswSystem1Only*** 1 The System 1 standard deviations will be used
to weight the System 1 portion of the observations. The System 2
standard deviations will be ignored. This option is only valid for
non-linear least squares models.

***cslswSystem2Only*** 2 The System 2 standard deviations will be used
to weight the System 2 portion of the observations. The System 1
standard deviations will be ignored.

***cslswSystem1AndSystem2*** 3 Both the System 1 and System 2 standard
deviations will be used to weight the observations. This option is only
valid for non-linear least squares models.
