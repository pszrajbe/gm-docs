# RemoveFromSelectedCells Method

### Description

The **RemoveFromSelectedCells** method removes one or more cells from
the current select set. Cells are removed by defining an array of rows
and an array of columns for the cells. The first item in the row array
specifies the row number for the first cell to remove. Likewise, the
first item in the column array specifies the column number of the first
cell to remove.

### Syntax

object.**RemoveFromSelectedCells(*numberCells, rows, columns*)**

### Elements

**object**

Required. The **GMDataview** object.

**numberCells**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Long\
***Description:*** The number of items in the cell array.

**rows**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Variant\
***Description:*** An array of row numbers for the cell rows to remove
from the selection.

**columns**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Variant\
***Description:*** An array of column numbers for the cell columns to
remove from the selection.

### Remarks

An error occurs if the **GMDataview.Type** property is not set to
*cell*.
