# CopyGeometryParallel Method

### Description

The **CopyGeometryParallel** method creates a geometry which mimics the
shape of the *InputGeometry* but is offset by a distance defined by
*OffsetDistance*. The return geometry is either a PolylineGeometry or a
PolygonGeometry.

### Syntax

object.**CopyGeometryParallel(*inputGeometry, InputPoint,
OffsetDistance, OffsetGeometry*)**

### Elements

**object**

Required. The **AdvancedGeoMathService** object.

**inputGeometry**

***I/O***: Input ***R/O***: Required ***DataType***: IDispatch \*\
***Description***: Must be either a LineGeometry, PolylineGeometry, or
PolygonGeometry.

**InputPoint**

***I/O***: Input ***R/O***: Required ***DataType***: Point \*\
***Description***: Determines which side of the *InputGeometry* to use
to create the *OffsetGeometry*.

**OffsetDistance**

***I/O***: Input ***R/O***: Required ***DataType***: double\
***Description***:

**OffsetGeometry**

***I/O***: Output ***R/O***: Required ***DataType***: IDispatch \*\*\
***Description***:

### Return Value

***DataType***: Boolean\
***Description***:

### Remarks

Category: PAdvGMth.AdvGeometryMath

Uses positional tolerance: Yes
