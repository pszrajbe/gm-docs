# AddToSelectedRows Method

### Description

The **AddToSelectedRows** method adds one or more rows of data to the
current select set. Rows are added as an array of row numbers.

### Syntax

object.**AddToSelectedRows(*numows, rows*)**

### Elements

**object**

Required. The **GMDataview** object.

**numrows**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Long\
***Description:*** The number of rows in the array.

**rows**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Variant\
***Description:*** An array of row numbers for the columns to add to the
current select set.

### Remarks

If the **GMDataview.SelectionType** property is not set to *row*, the
existing selection type is cleared before the current selection is
added.
