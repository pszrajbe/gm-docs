# BreakLinearGeometryWithPoint Method

### Description

The **BreakLinearGeometryWithPoint** method creates two new geometry
objects by breaking an existing linear geometry object at a specified
break point. This method should be used in commands to allow the
breaking of existing linework while digitizing so that clean linework
(for example, nodes at intersections) can be maintained.

### Syntax

object.**BreakLinearGeometryWithPoint(*inputGeometry, breakPoint,
outputGeom1, outputGeom2*)**

### Elements

**object**

Required. The **AdvancedGeoMathService** object.

**inputGeometry**

***I/O***: Input ***R/O***: Required ***DataType***: IDispatch \*(\
***Description***:

**breakPoint**

***I/O***: Input ***R/O***: Required ***DataType***: Point \*\
***Description***:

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
