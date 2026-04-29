# AddToSelectedColumns Method

### Description

The **AddToSelectedColumns** method adds one or more columns of data to
the current select set. Columns are added as an array of column numbers.

### Syntax

object.**AddToSelectedColumns(*column, columns*)**

### Elements

**object**

Required. The **GMDataview** object.

**column**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Long\
***Description:*** The number of columns in the array.

**columns**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Variant\
***Description:*** An array of column numbers for the columns to add to
the current select set.

### Remarks

If the **GMDataview.Selection.Type** property is not set to *column*,
the existing selection type is cleared before the current selection is
added.
