# GetColumnType Method

### Description

The **GetColumnType** method returns the field type of the database
field associated with the specified column. This method requires the
column number as input.

### Syntax

object.**GetColumnType(*column, attrType*)**

### Elements

**object**

Required. The **GMDataview** object.

**column**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Long\
***Description:*** The column number for which to return the column
type.

**attrType**

***I/O:*** Output ***R/O:*** Required ***DataType:*** Long\
***Description:*** A long value representing the field type for the
column\'s associated database field.

[![](list.gif){border="0" width="12"
height="11"}](DV_untitled00000099.htm) Select to display values for this
argument.

### Remarks

The field type is set by the **Type** property of the column\'s
associated database field.
