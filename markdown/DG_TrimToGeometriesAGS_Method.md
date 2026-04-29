# TrimToGeometries Method

### Description

The purpose of the **TrimToGeometries** method is to trim a geometry to
another geometry which crosses it, in order to fix overshoots so that
clean topology can be maintained.

### Syntax

object.**TrimToGeometries(*InputGeometry, InputPoint,
CrossingGeometries, NewGeometry, TrimmedGeometry)* )**

### Elements

**object**

Required. The **AdvancedGeoMathService** object.

**InputGeometry**

***I/O***: Input ***R/O***: Required ***DataType***: IDispatch \*\
***Description***:

**InputPoint**

***I/O***: Input ***R/O***: Required ***DataType***: Point \*\
***Description***: Defines which side of the *InputGeometry* is to be
trimmed.

**CrossingGeometries**

***I/O***: Input ***R/O***: Required ***DataType***: IDispatch \*\
***Description***: A set of candidate geometries to which to trim.

**NewGeometry**

***I/O***: Output ***R/O***: Required ***DataType***: IDispatch \*\*\
***Description***:

**TrimmedGeometry**

***I/O***: Output ***R/O***: Required ***DataType***: IDispatch \*\*\
***Description***:

### Return Value

***DataType***: Boolean\
***Description***:

### Remarks

Category: PAdvGMth.AdvGeometryMath

Uses positional tolerance: Yes
