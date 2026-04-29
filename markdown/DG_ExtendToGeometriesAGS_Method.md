# ExtendToGeometries Method

### Description

The purpose of the **ExtendToGeometries** method is to extend a geometry
to another geometry, in order to fix undershoots so that clean topology
can be maintained.

### Syntax

object.**ExtendToGeometries( *InputGeometry, InputPoint,
TargetGeometries, NewGeometry, ExtendedGeometry, AppendSegment*)**

### Elements

**object**

Required. The **AdvancedGeoMathService** object.

**InputGeometry**

***I/O***: Input ***R/O***: Required ***DataType***: IDispatch \*\
***Description***:

**InputPoint**

***I/O***: Input ***R/O***: Required ***DataType***: Point \*\
***Description***: Defines which side of the *InputGeometry* is to be
extended.

**TargetGeometries**

***I/O***: Input ***R/O***: Required ***DataType***: IDispatch \*\
***Description***: A set of candidate geometries to which to extend.

**NewGeometry**

***I/O***: Output ***R/O***: Required ***DataType***: IDispatch \*\*\
***Description***:

**ExtendedGeometry**

***I/O***: Output ***R/O***: Required ***DataType***: IDispatch \*\*\
***Description***:

**AppendSegment**

***I/O***: Input ***R/O***: Optional ***DataType***: VARIANT\
***Description***:

### Return Value

***DataType***: Boolean\
***Description***:

### Remarks

Category: PAdvGMth.AdvGeometryMath

Uses positional tolerance: Yes
