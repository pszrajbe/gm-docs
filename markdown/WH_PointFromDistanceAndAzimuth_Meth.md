# PointFromDistanceAndAzimuth Method

### Description

The **PointFromDistanceAndAzimuth** method returns a point a given
distance (in meters) and an azimuth (in radians) away from a point
geometry in the specified reference space. This method is only valid for
**PointGeometry** objects.

### Syntax

object.**PointFromDistanceAndAzimuth(*Distance, Azimuth,
GeneratedPoint*)**

### Elements

**object**

Required. The **MeasurementService** object.

**Distance**

***I/O***: Input ***R/O:*** Required ***DataType:*** Double\
***Description:*** The distance in meters from the
**MeasurementService.Geometry** point object to the generated point

**Azimuth**

***I/O***: Input ***R/O:*** Required ***DataType:*** Double\
***Description:*** The azimuth in radians (defined clockwise from north)
defining the direction from the **MeasurementService.Geometry** point
object to the generated point

**GeneratedPoint**

***I/O***: Output ***R/O:*** Required ***DataType:*** Point object\
***Description:*** The point that is the specified distance and azimuth
away from the **MeasurementService.Geometry** point object

### Remarks

The **CoordSystem** and **Geometry** properties must be set prior to
calling this method, and the **Geometry** property is restricted to
being a **PointGeometry** object. If these conditions are not met, an
error is thrown.

The input Distance and Azimuth reference the projection plane when the
**ReferenceSpace** property setting is *gmcssProjection*. They reference
the surface of the reference ellipsoid when the **ReferenceSpace**
property setting is *gmcssGeographic*. The projection and ellipsoid are
as defined by the **CoordSystem** property.

The coordinates of the generated point reference the coordinate system
of the **CoordSystem** property.

Azimuths are by definition calculated with regard to only x and y (on
the surface of either the projection plane or the ellipsoid). Thus the
**TwoD** property setting has very little impact on this method. For the
projection reference space the elevation of the projection plane makes
no difference in the generation of the output point, so the **TwoD**
property has no impact. For the geographic reference space, when the
**TwoD** property is False, the height coordinate of the origin of the
**PointGeometry** object (that has been assigned to the **Geometry**
property) is used to adjust the ellipsoid radius used in the geodesic
calculation of the output point, so the distance and azimuth are
measured on the surface of this slightly adjusted ellipsoid. Regardless
of the setting of the **TwoD** property, the height coordinate of the
starting point geometry is copied to be the height coordinate of the
generated point geometry.
