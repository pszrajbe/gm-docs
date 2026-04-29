# SetCoordSystemObject Method

### Description

The **SetCoordSystemObject** method creates or updates a coordinate
system in the database.

### Syntax

object.**SetCoordSystemObject(*CSGUID, CoordSystem*)**

### Elements

**object**

Required. The **MetadataService** object.

**CSGUID**

***I/O***: Input ***R/O***: Optional ***DataType***: string\
***Description***: The CSGUID argument specifies the coordinate system
to be created or updated.

**CoordSystem**

***I/O***: Input ***R/O***: Required ***DataType***: CoordSystem object\
***Description:*** The **CoordSystem** object is updated or created in
the coordinate system table of the database. If the CSGUID parameter is
NULL or an empty string, then the first row of the coordinate system
table is updated. If the coordinate system table is empty, then a new
row is created from the input **CoordSystem**. If the parameter is a
valid GUID string, then the coordinate system table is scanned for a
GUID that matches the one supplied. If a match is found, the row
corresponding to that GUID is updated. Otherwise, a new row is inserted
into the coordinate system table. Note that this method can only work on
a read/write server.

### Remarks

If the connection to the server is read-only or the underlying metadata
tables do not exist, this method throws an exception and no changes are
made to the coordinate system table in the database.
