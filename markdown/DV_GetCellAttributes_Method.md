# GetCellAttributes Method

### Description

The **GetCellAttributes** method returns the data type (Double, Long,
and so forth) and read-write characteristic for the data in a specified
cell. The cell is specified by its row and column values. The data type
returns as a Long value that corresponds to a **GField.Type** constant.
The read-write characteristic returns as a Boolean.

### Syntax

object.**GetCellAttributes(*row, column, dataType, readOnly*)**

### Elements

**object**

Required. The **GMDataview** object.

**row**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Long\
***Description:*** The row number of the cell whose attributes are to be
returned.

**column**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Long\
***Description:*** The column number of the cell whose attributes are to
be returned.

**dataType**

***I/O:*** Output ***R/O:*** Required ***DataType:*** Long\
***Description:*** A long value corresponding to the data type of the
specified cell.

[![](list.gif){border="0" width="12"
height="11"}](DV_untitled00000099.htm) Select to display values for this
argument.

**readOnly**

***I/O:*** Output ***R/O:*** Required ***DataType:*** Boolean\
***Description:*** Indicates if the contents of the specified cell can
be modified. If this argument is **True**, the cell contents can be
changed.

### Remarks
