# SetElement Method

### Description

The **SetElement** method sets an individual element in a **Matrix**
object given the row and column of the object.

### Syntax

object.**SetElement(*row, column, value*)**

### Elements

**object**

Required. The **Matrix** object.

**row**

***I/O***: Input ***R/O:*** Required ***DataType:*** Long\
***Description***: The row index of the element in the matrix. Must be
between 0 and 3.

**column**

***I/O***: Input ***R/O:*** Required ***DataType:*** Long\
***Description***: The column index of the element in the matrix. Must
be between 0 and 3.

**value**

***I/O***: Input ***R/O:*** Required ***DataType:*** Double\
***Description***: The new value of the element at the specified row and
column.
