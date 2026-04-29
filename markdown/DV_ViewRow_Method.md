# ViewRow Method

### Description

The **ViewRow** method places a data row at a specified position in the
visible Data View grid. The row is specified by its row number. The
position is specified relative to the top of the visible grid. For
example, a position of 5 places the specified row at the fifth row from
the top of the visible grid.

### Syntax

object.**ViewRow(*row, position*)**

### Elements

**object**

Required. The **GMDataview** object.

**row**

***I/O*** Input ***R/O:*** Required ***DataType:*** Long\
***Description:*** The number for the row to display.

**position**

***I/O*** Input ***R/O:*** Required ***DataType:*** Long\
***Description:*** The number of rows from the top of the visible Data
View grid at which to display the specified row.

### Remarks
