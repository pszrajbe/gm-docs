# Perimeter Property

### Description

The **Perimeter** property returns the distance around the perimeter of
the specified geometry object. The return value depends on the geometry
type. Possible return values are as follows:

  ------------------------------- ----------------------------------------------------------------------------------------------------
  **Geometry Object**             **Return Value**
  **PointGeometry**               Always returns 0
  **OrientedPointGeometry**       Always returns 0
  **TextPointGeometry**           Always returns 0
  **LineGeometry**                Always returns 0
  **ArcGeometry**                 Always returns 0
  **PolylineGeometry**            Always returns 0
  **CompositePolylineGeometry**   Always returns 0
  **PolygonGeometry**             Returns the perimeter of the polygon
  **CompositePolygonGeometry**    Returns the perimeter of the composite polygon
  **BoundaryGeometry**            Returns the perimeter of the exterior boundary geometry plus the perimeter of the hole(s) geometry
  **RectangleGeometry**           Returns the perimeter of the rectangle
  **GeometryCollection**          Returns the cumulative perimeter of all geometries in the collection
  ------------------------------- ----------------------------------------------------------------------------------------------------

### Syntax

object.**Perimeter**

### Elements

**object**

Required. The **MeasurementService** object.

### DataType

Read-only Double

### Remarks

When the **TwoD** property setting is *True* and the **ReferenceSpace**
property setting is *gmcssProjection* perimeter is calculated on the
projection plane surface, ignoring height values. When the **TwoD**
property setting is *True* and the **ReferenceSpace** property setting
is *gmcssGeographic* perimeter is calculated on the surface of the
reference ellipsoid (also ignoring height values). When the **TwoD**
property setting is *False* and the **ReferenceSpace** property setting
is *gmcssProjection* perimeter is calculated using x and y on the
projection plane and height above or below the projection plane. When
the **TwoD** property setting is *False* and the **ReferenceSpace**
property setting is *gmcssGeographic* perimeter is calculated as a
three-dimensional chord distance in geocentric space (this removes
projection distortions but may cut through the ellipsoid). In all cases,
the projection and ellipsoid are as defined by the **CoordSystem**
property.

A **CompositePolygonGeometry** (either alone or when used within a
boundary or collection geometry) may contain arc geometries. These arcs
are stroked as a part of the perimeter measurement calculation. This
stroking is done such that the overall error introduced by the stroking
will not exceed 0.01 meter for the geometry object being measured.
