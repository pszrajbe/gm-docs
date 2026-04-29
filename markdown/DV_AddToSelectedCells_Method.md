# AddToSelectedCells Method

### Description

The **AddToSelectedCells** method adds one or more cells to the current
select set. Cells are added by defining an array of rows and an array of
columns for the cells. The first item in the row array specifies the row
number for the first cell to add. Likewise, the first item in the column
array specifies the column number of the first cell to add.

### Syntax

object.**AddToSelectedCells(*numberOfColumns, rows, columns*)**

### Elements

**object**

Required. The **GMDataview** object.

**numberOfColumns**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Long\
***Description:*** The number of items in the cell array.

**rows**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Variant\
***Description:*** An array of row numbers for the cell rows to add to
the selection.

**columns**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Variant\
***Description:*** An array of column numbers for the cell columns to
add to the selection.

### Remarks

If the **GMDataview.SelectionType** property is not set to
*gmdvCellSelection*, the existing selection type is cleared before the
current selection is added.
