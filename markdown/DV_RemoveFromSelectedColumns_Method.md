# RemoveFromSelectedColumns Method

### Description

The **RemoveFromSelectedColumns** method removes one or more columns of
data from the current select set. Columns are removed as an array of
column numbers.

### Syntax

object.**RemoveFromSelectedColumns(*numberColumns, columns*)**

### Elements

**object**

Required. The **GMDataview** object.

**numberColumns**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Long\
***Description:*** The number of columns in the array.

**columns**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Variant\
***Description:*** An array of column numbers for the columns to remove
from the current select set.

### Remarks

An error occurs if the **GMDataviewType** property is not set to
*gmdvColumnSelection*.
