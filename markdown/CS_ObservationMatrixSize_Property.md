# ObservationMatrixSize Property

### Description

The **ObservationMatrixSize** property returns the number which is both
the row and column size for the covariance statistics matrices which are
related to observation data. This number is based upon current property
settings and is provided regardless of whether or not the transformation
has actually been calculated.

### Syntax

object.**ObservationMatrixSize**

### Elements

**object**

Required. The **LeastSquares** object.

### DataType

Read-only Long

### Remarks

The value of the **ObservationMatrixSize** property is determined by the
dimension and linearity of the model (**Is3d** and **IsLinear**
properties, based upon model type) and by the number of control point
type observations (**Observations.ControlPointCount**).
