# GetCoordSystemFromCRSCode Method

### Description

The **GetCoordSystemFromCRSCode** method returns a coordinate system
that corresponds to the given CRS (Coordinate Reference System) code.

### Syntax

object.**GetCoordSystemFromCRSCode(*nCRSCode*)**

### Elements

**object**

Required. The **GeoreferenceService** object.

**nCRSCode**

***I/O***: Input ***R/O***: Required ***DataType***: Long\
***Description***: A CRS code which is used to define a coordinate
system object with the necessary coordinate system information (base
storage type, projection algorithm, geodetic datum, vertical datum,
units, and so forth).

### Return Value

***DataType***: **CoordSystem**\
***Description***: The coordinate system object that corresponds to the
given CRS code. The method returns an error if the given CRS code cannot
be interpreted.

### Remarks

The CRS codes interpreted by this method are defined in Annex B of the
OGC (Open Geospatial Consortium, Inc.) document *OpenGIS Web Map Server
Implementation Specification* (OGC document reference number 06-042) and
within that Annex are restricted to Layer CRS using the "CRS" namespace.
