# TwoD Property

### Description

The **TwoD** property specifies whether measurements will be
two-dimensional (coordinate heights are ignored) or three-dimensional
(coordinate heights are used).

### Syntax

object.**TwoD**

### Elements

**object**

Required. The **MeasurementService** object.

### DataType

Read-write Boolean

### Remarks

The default value for the **TwoD** property is *True*.

This property applies to length and perimeter measurements.

This property does not apply to area or forward and back azimuth
measurements or to the generation of a point a given distance and
azimuth from another point. For all of these measurements the
calculation simply ignores the **TwoD** property and always returns a
result calculated as though the **TwoD** property is *True* (height
coordinates are ignored).

With regard to the **PointFromDistanceandAzimuth** method, the distance
and azimuth calculations are always 2D. However, when the **TwoD**
property is False and the **ReferenceSpace** property is
*gmcssGeographic*, the height value of the input point is used to adjust
the ellipsoid radius so that the surface on which the 2D measurement
takes place is at the height of the input point.
