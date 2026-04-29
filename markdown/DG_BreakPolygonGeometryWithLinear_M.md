# BreakPolygonGeometryWithLinear Method

### Description

The **BreakPolygonGeometryWithLinear** creates two new polygon or
composite geometry objects by breaking an polygon geometry. The method
uses a linear geometry object to break the geometry.

### Syntax

BreakPolygonGeometryWithLinear**(*polygonGeometry, linearGeometry,
outputGeom1, outputGeom2*)**

### Elements

**polygonGeometry**

***I/O***: Input ***R/O***: Required ***DataType***: Object\
***Description:*** The polygon geometry to break. This geometry can only
be a polygon or a composite polygon geometry.

**linearGeometry**

***I/O***: Input ***R/O***: Required ***DataType***: Object\
***Description***: The geometry that splits the polygon geometry. This
geometry can be a line, arc, polyline or a composite polyline geometry.

**outputGeom1**

***I/O***: Output ***R/O***: Required ***DataType***: Object\
***Description***: The first geometry created by splitting the polygon
geometry. This can be a polygon or a composite polygon geometry
(depending on the input geometry).

**outputGeom2**

***I/O***: Output ***R/O***: Required ***DataType***: Object\
***Description***: The second geometry created by splitting the polygon
geometry. This can be a polygon or a composite polygon geometry
(depending on the input geometry).

### Remarks

The end points of the linear geometry have to be on the polygon geometry
for them to be valid.
