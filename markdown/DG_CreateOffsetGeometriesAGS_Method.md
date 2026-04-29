# CreateOffsetGeometries Method

### Description

The **CreateOffsetGeometries** method creates two geometries which mimic
the shape of the *InputGeometry* but are offset by a distance defined by
*OffsetDistance*. The returned geometries will be either
PolylineGeometries or PolygonGeometries.

### Syntax

object.**CreateOffsetGeometries(*InputGeometry, OffsetDistance,
RightGeometry, LeftGeometry*)**

### Elements

**object**

Required. The **AdvancedGeoMathService** object.

**InputGeometry**

***I/O***: Input ***R/O***: Required ***DataType***: IDispatch \*\
***Description***: Must be either a LineGeometry, PolylineGeometry, or
PolygonGeometry.

**OffsetDistance**

***I/O***: Input ***R/O***: Required ***DataType***: double\
***Description***:

**RightGeometry**

***I/O***: Output ***R/O***: Required ***DataType***: IDispatch \*\*\
***Description***: Returns the offset geometries where right is defined
by the direction of the points of the *InputGeometry*.

**LeftGeometry**

***I/O***: Output ***R/O***: Required ***DataType***: IDispatch \*\*\
***Description***: Returns the offset geometries where left is defined
by the direction of the points of the *InputGeometry*.

### Return Value

***DataType***: Boolean\
***Description***:

### Remarks

Category: PAdvGMth.AdvGeometryMath

Uses positional tolerance: Yes
