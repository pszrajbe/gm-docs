# ApplyResidualSmoothing Property

### Description

The **ApplyResidualSmoothing** property is a Boolean property which
controls whether or not the residual smoothing technique will be applied
during point transformations (during calls to the **TransformPoint** and
**TransformPoints** methods). When used, residual smoothing is applied
to a point after it has been transformed by the transformation derived
by the **CalculateTransformation** method. The algorithm involves
interpolation of the residual field. For a given point following
transformation by the least squares derived transformation, an
interpolated residual is then added to the point, in effect adjusting
for the discrepancies between the original control points and the least
squares adjusted control points. More descriptively, points close to
least squares adjusted control points are "pulled" towards the
corresponding original control points, with adjusted control points
being transformed onto the corresponding original control points
exactly.

### Syntax

object.**ApplyResidualSmoothing**

### Elements

**object**

Required. The **LeastSquares** object.

### DataType

Read-Write Boolean

### Remarks

When this property is set *True*, the
**LeastSquares.ResidualSmoothingExponent** property must also be set.
