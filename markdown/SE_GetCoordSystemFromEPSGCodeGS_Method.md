# GetCoordSystemFromEPSGCode Method

### Description

The **GetCoordSystemFromEPSGCode** method returns a coordinate system
that corresponds to the given EPSG code.

### Syntax

object.**GetCoordSystemFromEPSGCode(*EPSGCode*)**

### Elements

**object**

Required. The **GeoreferenceService** object.

**EPSGCode**

***I/O***: Input ***R/O***: Required ***DataType***: Long\
***Description***: The given EPSG code.

### Return Value

***DataType***: **CoordSystem**\
***Description***: The coordinate system that corresponds to the given
EPSG code.

### Remarks

If a coordinate system that corresponds to the given EPSG code could not
be generated, an error is returned.
