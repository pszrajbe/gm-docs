# GetEssentiallyIdenticalCoordSystemObject Method

### Description

The **GetEssentiallyIdenticalCoordSystemObject** method retrieves a
coordinate system object that is essentially identical to the specified
coordinate system.

### Syntax

object.**GetEssentiallyIdenticalCoordSystemObject(*Input CoordSystem,
Output CoordSystem*)**

### Elements

**object**

Required. The **MetadataService** object.

**Input CoordSystem**

***I/O***: Input ***R/O***: Required ***DataType***: CoordSystem object\
***Description***: The Input **CoordSystem** argument specifies the
coordinate system to be used as the search criterion.

**Output CoordSystem**

***I/O***: Input ***R/O***: Required ***DataType***: CoordSystem object\
***Description:*** The **CoordSystem** object retrieved from the
coordinate system table of the database. The coordinate system table is
first searched by the GUID of the Input CoordSystem parameter. If a
match is found, the matching coordinate system is returned. If no match
is found, the input coordinate system is compared to each of the
coordinate systems in the databse. If one is found to be essentially
identical to the input coordinate system, the identical coordinate
system is returned. Otherwise, no coordinate system is returned and an
exception is thrown.

### Remarks

If the coordinate system table of the database is empty or the
underlying metadata tables do not exist, this method throws an exception
and no coordinate system is returned.
