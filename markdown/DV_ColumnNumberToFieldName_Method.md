# ColumnNumberToFieldName Method

### Description

The **ColumnNumberToFieldName** method returns the **GField** object\'s
name for the specified Data View column. The **GField** object is owned
by the active **GRecordset** object.

### Syntax

object.**ColumnNumberToFieldName(*column, fieldname*)**

### Elements

**object**

Required. The **GMDataview** object.

**column**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Long\
***Description:*** The column number for the column whose corresponding
**GField** object name is to be returned.

**fieldname**

***I/O:*** Output ***R/O:*** Required ***DataType:*** String\
***Description:*** The name of the **GField** object corresponding to
the specified Data View column.

### Remarks
