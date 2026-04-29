# ExtractGeometry Method

### Description

The **ExtractGeometry** method creates a new geometry object by
extracting from an existing geometry. This method lets you create a new
geometry object by extracting parts of an existing geometry between two
specified points. This method is intended to be used in commands to
digitize using existing geometry.

### Syntax

object.**ExtractGeometry(*\*StartPt, \*EndPt, bReversePoints,
\*InputGeometry, \*\*OutputGeometry*)**

### Elements

**object**

Required. The **GeoMathService** object.

**StartPt**

***I/O***: Input ***R/O***: Required ***DataType***: Point\
***Description***:

**EndPt**

***I/O***: Input ***R/O***: Required ***DataType***: Point\
***Description***:

**bReversePoints**

***I/O***: Input ***R/O***: Required ***DataType***: VARIANT_BOOL\
***Description***:

**InputGeometry**

***I/O***: Input ***R/O***: Required ***DataType***: IDispatch\
***Description***:

**OutputGeometry**

***I/O***: Output ***R/O***: Required ***DataType***: IDispatch\
***Description***:

### Return Value

***DataType***: None\
***Description***:

### Remarks

Category: PGeoMath.GeometryMath

Uses positional tolerance: Yes
