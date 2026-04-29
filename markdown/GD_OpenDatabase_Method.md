# OpenDatabase Method

### Description

The **OpenDataBase** method opens an existing database.

### Syntax

object.**OpenDatabase(*name,*** ***exclusive,*** ***readonly, ModTrack,
Source*)**

### Elements

**object**

Required. The **GDatabase** object.

**name**

***I/O***: Input ***R/O:*** Required ***DataType:*** String\
***Description:*** The path and filename of the database to open.

**exclusive**

***I/O***: Input ***R/O:*** Optional ***DataType:*** Variant\
***Description:*** Specifies if the database is to be opened for
exclusive (non-shared) or shared access. A value of 1 opens the database
as exclusive; a value of 0 opens the database as shared. By default, the
database is opened for exclusive access.

**readonly**

***I/O***: Input ***R/O:*** Optional ***DataType:*** Variant\
***Description:*** Specifies if the database is to be opened for
read-only or read/write access. A value of 1 opens the database with
read-only access; a value of 0 opens the database with read/write
access. By default, the database is opened for read/write access.

**ModTrack**

***I/O***: Input ***R/O:*** Optional ***DataType:*** Variant\
***Description:*** Specifies if modification tracking should be
performed. The default value is **True** (modification tracking
enabled). A value of **False** does not guarantee that the server will
not perform any internal tracking. Instead, it means that modification
tracking is not explicitly enabled.

------------------------------------------------------------------------

**Note:** If the server does not support modification tracking, this
argument setting has no effect.

------------------------------------------------------------------------

**Source**

***I/O***: Input ***R/O:*** Optional ***DataType:*** Variant\
***Description:*** A string expression specifying the ODBC connect
arguments. This argument is only applicable if the *exclusive* and
*readonly* arguments are set to supply a source string.

### Remarks
