# CreateDatabase Method

### Description

The **CreateDataBase** method creates a new database.

### Syntax

object.**CreateDatabase(*name,*** ***locale*)**

### Elements

**object**

Required. The **GDatabase** object.

**name**

***I/O***: Input ***R/O:*** Required ***DataType:*** String\
***Description:*** The file name of the database being created. If the
database is not to be located in the current working directory, supply
the full path and filename. If a filename extension is not included,
\"*.MDB*\" is appended.

**locale**

***I/O***: Input ***R/O:*** Required ***DataType:*** String\
***Description:*** The collating order used in creating the database.
After creation, the collating order can be reviewed through the
**CollatingOrder** property.

[![](list.gif){border="0" width="12"
height="11"}](GD_untitled00000104.htm) Select to display values for this
argument.

### Remarks
