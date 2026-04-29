# GetCRSCodeFromCoordSystem Method

### Description

The **GetCRSCodeFromCoordSystem** method returns a CRS (Coordinate
Reference System) code from the given coordinate system object.

### Syntax

object.**GetCRSCodeFromCoordSystem(*pCoordSystem*)**

### Elements

**object**

Required. The **GeoreferenceService** object.

**pCoordSystem**

***I/O***: Input ***R/O***: Required ***DataType***: **CoordSystem**\
***Description***: A coordinate system pointer.

### Return Value

***DataType***: Long\
***Description***: The corresponding CRS code, if such a CRS code
exists. The method returns an error if no corresponding CRS code can be
found.

### Remarks

The CRS codes interpreted by this method are defined in Annex B of the
OGC (Open Geospatial Consortium, Inc.) document *OpenGIS Web Map Server
Implementation Specification* (OGC document reference number 06-042) and
within that Annex are restricted to Layer CRS using the "CRS" namespace.
