# GetTables Method

### Description

The **GetTables** method returns an array of table names for all tables
in the active database.

### Syntax

object.**GetTables(*lTableMask, vTables*)**

### Elements

**object**

Required. The **MetaDataService** object.

**ITableMask**

***I/O***: Input/Output ***R/O:*** Required ***DataType:*** Long\
***Description:*** Each bit represents the type of table to include in
the output array. A mask of zero will return all tables.

[![](list.gif){border="0" width="12"
height="11"}](SE_untitled00000077.htm) Select to display values for this
argument.

**vTables**

***I/O***: Input/Output ***R/O:*** Required ***DataType:*** Variant\
***Description:*** An array of table names for the specified database.

### Remarks
