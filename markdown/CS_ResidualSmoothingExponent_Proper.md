# ResidualSmoothingExponent Property

### Description

The **ResidualSmoothingExponent** property defines the exponent used in
the residual smoothing algorithm which may optionally be applied during
the transformation of points (during calls to the **TransformPoint** and
**TransformPoints** methods). The effect of the exponent in this
algorithm is to control the rate of decrease of influence of a control
point on a transformed point, as the transformed point moves away from
the control point. The larger the exponent, the greater the decrease of
influence as the point moves away. Stated differently, as the exponent
increases, the effect of a nearby control point (as opposed to a
further-away control point) upon a transformed point increases. The
nearby point exerts a stronger pull on the transformed point.

### Syntax

object.**ResidualSmoothingExponent**

### Elements

**object**

Required. The **LeastSquares** object.

### DataType

Read-Write Double

### Remarks

When used, residual smoothing is applied to a point after it has been
transformed by the transformation derived by the
**CalculateTransformation** method. The algorithm involves interpolation
of the residual field. For a given point following transformation by the
least squares derived transformation, an interpolated residual is then
added to the point, in effect adjusting for the discrepancies between
the original control points and the least squares adjusted control
points. More descriptively, points close to least squares adjusted
control points are "pulled" towards the corresponding original control
points, with adjusted control points being transformed onto the
corresponding original control points exactly.
