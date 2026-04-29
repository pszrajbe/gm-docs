# Length Property

### Description

The **Length** property returns the length (in meters) of the specified
geometry object. The return value depends on the geometry type. Possible
return values are as follows:

  ------------------------------- --------------------------------------------------------------------------------
  **Geometry Object**             **Return Value**
  **PointGeometry**               Always returns 0
  **OrientedPointGeometry**       Always returns 0
  **TextPointGeometry**           Always returns 0
  **LineGeometry**                Returns length from starting to ending points
  **ArcGeometry**                 Returns length from starting to ending points
  **PolylineGeometry**            Returns cumulative distance from first to last point in the polyline
  **CompositePolylineGeometry**   Returns cumulative distance from first to last point in the composite polyline
  **PolygonGeometry**             Always returns 0
  **CompositePolygonGeometry**    Always returns 0
  **BoundaryGeometry**            Always returns 0
  **RectangleGeometry**           Always returns 0
  **GeometryCollection**          Returns the cumulative length of all geometries in the collection
  ------------------------------- --------------------------------------------------------------------------------

### Syntax

object.**Length**

### Elements

**object**

Required. The **MeasurementService** object.

### DataType

Read-only Double

### Remarks

When the **TwoD** property setting is *True* and the **ReferenceSpace**
property setting is *gmcssProjection* length is calculated on the
projection plane surface, ignoring height values. When the **TwoD**
property setting is *True* and the **ReferenceSpace** property setting
is *gmcssGeographic* length is calculated on the surface of the
reference ellipsoid (also ignoring height values). When the **TwoD**
property setting is *False* and the **ReferenceSpace** property setting
is *gmcssProjection* length is calculated using x and y on the
projection plane and height above or below the projection plane. When
the **TwoD** property setting is *False* and the **ReferenceSpace**
property setting is *gmcssGeographic* length is calculated as a
three-dimensional chord distance in geocentric space (this removes
projection distortions but may cut through the ellipsoid). In all cases,
the projection and ellipsoid are as defined by the **CoordSystem**
property.

A **CompositePolylineGeometry** may contain arc geometries. These arcs
and stand-alone **ArcGeometry** objects are stroked as a part of the
length measurement calculation. This stroking is done such that the
overall error introduced by the stroking will not exceed 0.01 meter for
the geometry object being measured.
