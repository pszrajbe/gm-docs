# GetSelectedCellRange Method

### Description

The **GetSelectedCellRange** method returns the row and column number of
the top-left and bottom-right cell in the current cell selection.

### Syntax

object.**GetSelectedCellRange(*topRow, topColumn, buttomRow,
buttomColumn*)**

### Elements

**object**

Required. The **GMDataview** object.

**topRow**

***I/O:*** Output ***R/O:*** Required ***DataType:*** Long\
***Description:*** The row number of the top-left cell in the current
cell selection.

**topColumn**

***I/O:*** Output ***R/O:*** Required ***DataType:*** Long\
***Description:*** The column number of the top-left cell in the current
cell selection.

**buttomRow**

***I/O:*** Output ***R/O:*** Required ***DataType:*** Long\
***Description:*** The row number of the bottom-right cell in the
current cell selection.

**buttomColumn**

***I/O:*** Output ***R/O:*** Required ***DataType:*** Long\
***Description:*** The column number of the bottom-right cell in the
current cell selection.

### Remarks

The **GetSelectedCellRange** method is only applicable if the selection
type is *gmdvCellSelection*. Otherwise, this method returns an error.
