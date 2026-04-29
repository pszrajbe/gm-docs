# GetEPSGCodeFromCoordSystem Method

### Description

The **GetEPSGCodeFromCoordSystem** method returns an EPSG code that
corresponds to the given coordinate system object.

### Syntax

object.**GetEPSGCodeFromCoordSystem(*pCoordSystem*)**

### Elements

**object**

Required. The **GeoreferenceService** object.

**pCoordSystem**

***I/O***: Input ***R/O***: Required ***DataType***: **CoordSystem**\
***Description***: The given coordinate system object.

### Return Value

***DataType***: Long\
***Description***: An EPSG code that corresponds to the given coordinate
system object.

### Remarks

If an EPSG code could not be found that corresponds to the given
coordinate system object, the return value is 32767. If an error occurs,
an error is returned.
