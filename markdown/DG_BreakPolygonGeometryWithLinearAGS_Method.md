# BreakPolygonGeometryWithLinear Method

### Description

The **BreakPolygonGeometryWithLinear** method creates two new polygon
geometry objects by breaking an existing polygon geometry object using a
specified linear geometry. This method should be used in commands to
allow the splitting of simple polygonal areas with a linear geometry;
for example, the splitting of parcel features.

### Syntax

object.**BreakPolygonGeometryWithLinear(*polygonGeometry,
linearGeometry, outputGeom1, outputGeom2*)**

### Elements

**object**

Required. The **AdvancedGeoMathService** object.

**polygonGeometry**

***I/O***: Input ***R/O***: Required ***DataType***: IDispatch \*\
***Description***:

**linearGeometry**

***I/O***: Input ***R/O***: Required ***DataType***: IDispatch \*\
*Description*:

**outputGeom1**

***I/O***: Output ***R/O***: Required ***DataType***: IDispatch \*\*\
***Description***:

**outputGeom2**

***I/O***: Output ***R/O***: Required ***DataType***: IDispatch \*\*\
***Description***:

### Return Value

***DataType***: none\
***Description***:

### Remarks

Category: PAdvGMth.AdvGeometryMath

Uses positional tolerance: Yes
