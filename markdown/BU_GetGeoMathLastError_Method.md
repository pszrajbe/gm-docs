# GetGeoMathLastError Method

### Description

The **GetGeoMathLastError** method retrieves information regarding the
last error that was encountered inside of any function in
GeoMathUtilities.

### Syntax

GetGeoMathLastError**(*number, source, description, helpFileName,
helpContextID*)**

### Elements

**number**

***I/O***: Output ***R/O:*** Required ***DataType:*** Long\
***Description***: It is a unique number corresponding to the error
encountered.

**source**

***I/O***: Output ***R/O:*** Required ***DataType:*** String\
***Description***: Source describes the source of the error. It may be
the name of a function or a .cpp filename.

**description**

***I/O***: Output ***R/O:*** Required ***DataType:*** String\
***Description***: This argument gives the description of the error
corresponding to the number.

**helpFileName**

***I/O***: Output ***R/O:*** Required ***DataType:*** String\
***Description***: This argument gives the helpfile name

**helpContextID**

***I/O***: Output ***R/O:*** Required ***DataType:*** Long\
***Description***: This argument gives the help file ContextID for the
error corresponding to the number.

### Remarks

All functions in PGeoMath and PAdvGMth libraries return a common error
number (2964, or -2147218540) on encountering an error. To retrieve
specific information relating to the error, call the
**GetGeoMathLastError** method.
