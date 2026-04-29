# SetColumnName Method

### Description

The **SetColumnName** method sets the column name in the **GMDataview**
object.

------------------------------------------------------------------------

**Note:** The **SetColumnName** method only affects the column name. It
does not change the name of the **GField** object supplying the data for
the column.

------------------------------------------------------------------------

### Syntax

object.**SetColumnName(*column, columnName*)**

### Elements

**object**

Required. The **GMDataview** object.

**column**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Long
***Description:*** The column number of the column whose name is being
specified.

**columnName**

**I/O:** Input ***R/O:*** Required ***DataType:*** String
***Description:*** The name for the specified column.

### Remarks
