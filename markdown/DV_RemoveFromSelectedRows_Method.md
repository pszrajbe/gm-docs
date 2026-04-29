# RemoveFromSelectedRows Method

### Description

The **RemoveFromSelectedRows** method removes one or more rows of data
from the current select set. Rows are removed as an array of row
numbers.

### Syntax

object.**RemoveFromSelectedRows(*numberRows, rows*)**

### Elements

**object**

Required. The **GMDataview** object.

**numberRows**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Long\
***Description:*** The number of rows in the array.

**rows**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Variant\
***Description:*** An array of row numbers for the columns to remove
from the current select set.

### Remarks

An error occurs if the **GMDataview.Type** property is not set to *row*.
