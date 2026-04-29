# IsCellHypertext Method

### Description

The **IsCellHypertext** method returns a Boolean value indicating if a
specified cell contains hypertext. If this method returns a **true**
value, the specified cell contains hypertext. If this method returns a
**False** value, the cell does not contain hypertext.

The cell to test is specifed by its row and column number.

### Syntax

object.**IsCellHypertext(*row, column, isHypertext*)**

### Elements

**object**

Required. The **GMDataview** object.

**row**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Long\
***Description:*** The row number for the cell.

**column**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Long\
***Description:*** The column number for the cell.

**IsHypertext**

***I/O:*** Output ***R/O:*** Required ***DataType:*** Boolean\
***Description:*** Returns a **True** value if the specified cell
contains hypertext. Returns a **False** value if the specified cell does
not contain hypertext.

### Remarks
