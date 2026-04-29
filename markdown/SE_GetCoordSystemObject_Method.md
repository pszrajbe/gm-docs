# GetCoordSystemObject Method

### Description

The **GetCoordSystemObject** method retrieves a coordinate system
object, which contains the specified coordinate system GUID. The
coordinate system to be retrieved is specified by the CSGUID parameter.

### Syntax

object.**GetCoordSystemObject(*CSGUID, CoordSystem*)**

### Elements

**object**

Required. The **MetadataService** object.

**CSGUID**

***I/O***: Input ***R/O***: Optional ***DataType***: String\
***Description***: The CSGUID argument specifies the coordinate system
to be retrieved.

**CoordSystem**

***I/O***: Input ***R/O***: Required ***DataType***: CoordSystem object\
***Description:*** The **CoordSystem** object retrieved from the
coordinate system table of the database. If the CSGUID parameter is NULL
or an empty string, then the coordinate system returned is the first one
found in the coordinate system table of the database. If the CSGUID
argument is a valid string, it is compared against rows in the
coordinate system table. If a match is found, a coordinate system is
returned. If the string cannot be found, then no coordinate system is
returned and an exception is thrown.

### Remarks

If the coordinate system table of the database is empty or the
underlying metadata tables do not exist, this method throws an exception
and no coordinate system is returned.
