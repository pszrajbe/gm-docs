# Area Property

### Description

The **Area** property returns the area (in square meters) of the
specified geometry object. The return value depends on the geometry
type. Possible return values are as follows:

  ------------------------------- -------------------------------------------------------------------------------------------
  **Geometry Object**             **Return Value**
  **PointGeometry**               Always returns 0
  **OrientedPointGeometry**       Always returns 0
  **TextPointGeometry**           Always returns 0
  **LineGeometry**                Always returns 0
  **ArcGeometry**                 Always returns 0
  **PolylineGeometry**            Always returns 0
  **CompositePolylineGeometry**   Always returns 0
  **PolygonGeometry**             Returns the area of the polygon
  **CompositePolygonGeometry**    Returns the area of the composite polygon
  **BoundaryGeometry**            Returns the area of the exterior boundary geometry minus the area of the hole(s) geometry
  **RectangleGeometry**           Returns the area of the rectangle
  **GeometryCollection**          Returns the cumulative area of all geometries in the collection
  ------------------------------- -------------------------------------------------------------------------------------------

### Syntax

object.**Area**

### Elements

*object*

Required. The **MeasurementService** object.

### DataType

Read-only Double

### Remarks

Area is always calculated in two dimensions regardless of the **TwoD**
property setting.

Area is calculated on the projection plane when the **ReferenceSpace**
property setting is *gmcssProjection*. Area is calculated on the surface
of the reference ellipsoid when the **ReferenceSpace** property setting
is *gmcssGeographic*. The projection and ellipsoid are as defined by the
**CoordSystem** property.

A **CompositePolygonGeometry** (either alone or when used within a
boundary or collection geometry) may contain arc geometries. These arcs
are stroked as a part of the area measurement calculation. This stroking
is done such that the overall error introduced by the stroking will not
exceed 0.01 square meter for the geometry object being measured.
