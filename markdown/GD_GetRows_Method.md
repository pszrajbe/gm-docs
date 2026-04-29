# GetRows Method

### Description

The **GetRows** method retrieves multiple rows of a **GRecordset**
object into a two-dimensional array. The array is indexed from 0. The
first array subscript identifies the field, and the second identifies
the row number. If more rows are requested than are available, the
returned array only contains the number of available rows.

### Syntax

object.**GetRows(*Rows*)**

### Elements

**object**

Required. The **GRecordset** object.

**Rows**

***I/O***: Input ***R/O:*** Required ***DataType:*** Variant\
***Description:*** The number of rows to retrieve.

### Return Value

***DataType:*** Variant\
***Description:*** An array of rows from the **GRecordset** object.

### Remarks

After the **GetRows** method is executed, the record pointer is
positioned at the next unread row. Therefore, when using successive
**GetRow** method calls to return all rows, use the **EOF** property to
check for the end of the recordset.

The **GetRows** method returns less than the number of requested rows if
either the end of the recordset is reached or if it cannot return a row
in the range requested.

**Note**: The maximum number of rows that the **GetRows** method can
retrieve is 32,768.
