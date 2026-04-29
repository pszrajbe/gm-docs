# FieldnameToColumnNumber Method

### Description

The **FieldnameToColumnNumber** method returns the **GMDataview** object
column number corresponding to the specified database field name. This
field must belong to the active **GRecordset** object.

### Syntax

object.**FieldnameToColumnNumber(*fieldname, column*)**

### Elements

**object**

Required. The **GMDataview** object.

**fieldname**

***I/O:*** Input ***R/O:*** Required ***DataType:*** String\
***Description:*** The name of the database field.

**column**

***I/O:*** Output ***R/O:*** Required ***DataType:*** Longg\
***Description:*** The column number of the specified database field.

### Remarks
