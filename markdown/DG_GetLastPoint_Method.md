# GetLastPoint Method

### Description

The **GetLastPoint** method returns the last point of the geometry
currently being digitized**.**

### Syntax

object.**GetLastPoint(*pointOut*)**

### Elements

**object**

Required. The **GeometryPlacementService** object.

**pointOut**

***I/O***: Output ***R/O:*** Required ***DataType:*** **Point** object\
***Description:*** The **Point** object representing the last point
added to the geometry.

### Return Value

***DataType:*** **Point** object\
***Description:*** This is the last point of the geometry currently
being digitized.

### Remarks

This method is typically used after after a call to the
**RemoveLastPoint** method.
