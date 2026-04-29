# Move Method

### Description

The **Move** method moves the position of the current record in a
**GRecordset** object. This move can be relative to the current position
or related to a specified bookmark.

### Syntax

object.**Move(*Rows,*** ***StartBookmark*)**

### Elements

**object**

Required. The **GRecordset** object.

**Rows**

***I/O***: Input ***R/O:*** Required ***DataType:*** Long\
***Description:*** The number of rows to move the record pointer. To
advance the record pointer toward the end of the recordset, specify a
positive number. To move the pointer toward the start of the record set,
specify a negative number.

**StartBookmark**

***I/O***: Input ***R/O:*** Optional ***DataType:*** Variant\
***Description:*** The bookmark relative to which the record point is
moved. The record pointer moves the number of rows (forward or
backwards) specified by the *Rows* argument from the specified bookmark.
Typically, a string variable holding a stored bookmark is supplied to
the *Startbookmark* variable.

### Remarks
