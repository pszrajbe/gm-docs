# LoadDirectory Method

### Description

The **LoadDirectory** method is used to initialize the service from an
existing XML file that conforms to the **GeocodingDirectory** XML
Schema.

### Syntax

object.**LoadDirectory(*Filename*)**

### Elements

**object**

Required. The **GeocodingDirectoryService** object.

**Filename**

***I/O***: Input ***R/O***: Required ***DataType***: String\
***Description***: The full pathname of an existing
**GeocodingDirectory** file. This pathname could be in the UNC format
for use in an enterprise server style of deployment.

### Return Value

***DataType***: None\
***Description***: A trappable error is raised if the specified file
does not exist, or if the path does not refer to a valid
**GeocodingDirectory** file.

### Remarks

This method must be called before any of the other methods; otherwise, a
trappable error is raised.
