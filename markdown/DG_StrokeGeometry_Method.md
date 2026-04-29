# StrokeGeometry Method

### Description

The **StrokeGeometry** method's purpose is to stroke parametric
geometries (like arcs and rectangles) to geometries containing only
points. If a CompositePolylineGeometry is composed of a
PolylineGeometry, ArcGeometry and PolylineGeometry, the resultant output
geometry is a PolylineGeomery containing the points in the first
PolylineGeometry, a stroked version of the ArcGeometry, and the points
in the second PolylineGeometry.

### Syntax

object.**StrokeGeometry(*InputGeometry, StrokedGeomtry*)**

### Elements

**object**

Required. The **GeometryMath** object.

**InputGeometry**

***I/O***: Input ***R/O***: Required ***DataType***: Object\
***Description***:

**StrokedGeomtry**

***I/O***: Output ***R/O***: Required ***DataType***: Object\
***Description***:

### Remarks

TextPointGeometry, OrientedPointGeometry, and PointGeometry are stroked
to a PointGeometry.

CompositePolygonGeometry, RectangleGeometry, and PolygonGeometry are
stroked to a PolygonGeometry.

CompositePolylineGeometry, ArcGeometry, LineGeometry, and
PolylineGeometry are stroked to a PolylineGeometry.
