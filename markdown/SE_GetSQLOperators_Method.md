# GetSQLOperators Method

### Description

The **GetSQLOperators** method returns a list of all SQL operators
supported by the underlying data server.

### Syntax

object.**GetSQLOperators(*vSQLOperators*)**

### Elements

**object**

Required. The **MetadataService** object.

**vSQLOperators**

***I/O***: Output ***R/O***: Required ***DataType***: Variant\
***Description***: The SQL operators are returned in the
**vSQLOperators** parameter as an array of strings. If the SQL
operators' table does not exist or is empty, then the returned list is a
zero length array. A zero length array is also returned if the
underlying metadata tables do not exist.

### Remarks
