# ForwardAzimuth Property

### Description

The **ForwardAzimuth** property returns the forward azimuth (in radians)
of a line or 2 point linestring geometry. The forward azimuth is the
azimuth of the line segment measured at the start-point. The returned
value is normalized to be between zero and two pi. The azimuth is
measured clockwise from north.

### Syntax

object.**ForwardAzimuth**

### Elements

**object**

Required. The **MeasurementService** object.

### DataType

Read-only Double

### Remarks

Azimuths are by definition calculated with regard to only x and y (on
the surface of either the projection plane or the ellipsoid). Thus the
**TwoD** property setting is ignored for azimuth calculation.

Azimuths are calculated on the projection plane when the
**ReferenceSpace** property setting is *gmcssProjection*. Azimuths are
calculated on the surface of the reference ellipsoid when the
**ReferenceSpace** property setting is *gmcssGeographic*. The projection
and ellipsoid are as defined by the **CoordSystem** property.
