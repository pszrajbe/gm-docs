# GetCoordSystemRecordset Method

### Description

The **GetCoordSystemRecordset** method retrieves a coordinate system
Recordset, which contains the specified coordinate system GUID. The
coordinate system to be retrieved is specified by the CSGUID parameter.

### Syntax

object.**GetCoordSystemRecordset(*CSGUID, GRecordset*)**

### Elements

**object**

Required. The **MetadataService** object.

**CSGUID**

***I/O***: Input ***R/O***: Optional ***DataType***: string\
***Description***: The CSGUID argument specifies the coordinate system
to be retrieved.

**GRecordset**

***I/O***: Input ***R/O***: Required ***DataType***: GRecordset\
***Description:*** The **Grecordset** object retrieved from the
coordinate system table of the database. The fields of the recordset
match the properties of the CoordSystem object. If the CSGUID parameter
is NULL or an empty string, then the coordinate system returned is the
first one found in the coordinate system table of the database. If the
CSGUID argument is a valid string, it is compared against rows in the
coordinate system table. If a match is found, a coordinate system is
returned. If the string cannot be found, then no coordinate system is
returned and an exception is thrown.

### Remarks

If the coordinate system table of the database is empty or the
underlying metadata tables do not exist, this method throws an exception
and no coordinate system is returned.
