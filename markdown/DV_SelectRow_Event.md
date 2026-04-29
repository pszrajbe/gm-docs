# SelectRow Event

### Description

The **SelectRow** event fires when a row has been selected.

### Syntax

object\_**SelectRow(*startRow*, *flag*, *endRow*)**

### Elements

**object**

Required. The **GMDataview** object

**startRow**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Long\
***Description:*** The row number for the row at the start of the
selection.

**flag**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Long\
***Description:*** The flag returns the select condition. The flag value
must be one of the valid Constants.

[](DV_untitled00000098.htm)[![](list.gif){border="0" width="12"
height="11"}](DV_untitled_newDT.htm) Select to display values for this
argument.

**endRow**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Long\
***Description:*** The row number of the last row of the selection.

### Remarks

If the select set consist of one row, the *startRow* and *endRow* values
are the same.
