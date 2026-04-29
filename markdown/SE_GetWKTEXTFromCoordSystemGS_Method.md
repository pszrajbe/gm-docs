# GetWKTEXTFromCoordSystem Method

### Description

The **GetWKTEXTFromCoordSystem** method returns a WKTEXT (Well-Known
Text) string that corresponds to the given coordinate system object.

### Syntax

object.**GetWKTEXTFromCoordSystem(*pCoordSystem*)**

### Elements

**object**

Required. The **GeoreferenceService** object.

**pCoordSystem**

***I/O***: Input ***R/O***: Required ***DataType***: **CoordSystem**\
***Description***: The given coordinate system object.

### Return Value

***DataType***: String\
***Description***: The WKTEXT string that corresponds to the given
coordinate system object.

### Remarks

This function does not involve a connection to Oracle by the Service.

If the given coordinate system does not have a corresponding WKTEXT
string, an error is returned.
