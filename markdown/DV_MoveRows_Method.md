# MoveRows Method

### Description

The **MoveRows** method moves one or more rows to a specified Data View
position. This method requires an array of one or more rows to move and
a target position. The target position is the position within the Data
View immediately preceding the new position desired for the rows.

### Syntax

object.**MoveRows(*count, from, to*)**

### Elements

**object**

Required. The **GMDataview** object.

**count**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Long\
***Description:*** The number of rows in the array of rows to move
(array is specified in the *from* argument)

**from**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Variant\
***Description:*** An array of row numbers for the rows that are to be
moved.

**to**

***I/O:*** Input ***R/O:*** Required ***DataType:*** Long\
***Description:*** The row number (position) immediately preceding the
desired target position.

### Remarks
