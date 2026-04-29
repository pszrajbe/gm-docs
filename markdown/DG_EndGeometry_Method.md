# EndGeometry Method

### Description

The **EndGeometry** method returns the digitized geometry.

### Syntax

object.**EndGeometry(*Geometry*)**

### Elements

**object**

Required. The **GeometryPlacementService** object.

**Geometry**

***I/O***: Output ***R/O:*** Required ***DataType:***\
***Description:*** Returns the current geometry in the coordinate system
of the Map View.

### Return Value

***DataType***: Long\
***Description:***

*Error_BeginEndViolation* Method called before Begin was called

*Error_InvalidProperties* Failure due to an invalid property

*Failure* Failure of some underlying service (such as **CreateObject**)

*Success* Success

*Error_InvalidGeometry* The current geometry is invalid

### Remarks

BeginGeometry and **EndGeometry** are complementary, and must be called
in exactly that order. For example, calling **BeginGeometry** and then
**EndGeometry** twice on the same object is not allowed.
