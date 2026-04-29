# StrokeGeometry Method

### Description

The purpose of the **StrokeGeometry** method is to stroke parametric
geometries (like arcs and rectangles) to geometries containing only
points. If a CompositePolylineGeometry is composed of a
PolylineGeometry, ArcGeometry, and PolylineGeometry, the resultant
output geometry is a PolylineGeomery that contains the points in the
first PolylineGeometry, a stroked version of the ArcGeometry, and the
points in the second PolylineGeometry.

TextPointGeometry, OrientedPointGeometry, and PointGeometry are stroked
to a PointGeometry.

CompositePolygonGeomtry, RectangleGeometry, and PolygonGeometry are
stroked to a PolygonGeometry.

CompositePolylineGeometry, ArcGeometry, LineGeometry, and
PolylineGeometry are stroked to a PolylineGeometry.

### Syntax

object.**StrokeGeometry(*InputGeometry, StrokedGeometry*)**

### Elements

**object**

Required. The **GeoMathService** object.

**InputGeometry**

***I/O***: Input ***R/O***: Required ***DataType***: IDispatch \*\
***Description***:

**StrokedGeometry**

***I/O***: Output ***R/O***: Required ***DataType***: IDispatch \*\*\
***Description***:

### Return Value

***DataType***: none\
***Description***:

### Remarks

Category: PGeoMath.GeometryMath

Uses positional tolerance: No
