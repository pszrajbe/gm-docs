# GetSelectedCells Method

### Description

The **GetSelectedCells** method returns the row and column numbers,
record identifiers, and field names for the data in the current select
set. The record identifiers are returned from the **GRecordset** object
currently active in the **GMDataview** object. The field names are the
names of the **GField** objects owned by the currently displayed
**GRecordset** object.

### Syntax

object.**GetSelectedCells(*rows, columns, recordids, fieldnames*)**

### Elements

**object**

Required. The **GMDataview** object.

**rows**

***I/O:*** Output ***R/O:*** Required ***DataType:*** Variant\
***Description:*** An array of row numbers for the rows contained in the
current select set.

**columns**

***I/O:*** Output ***R/O:*** Required ***DataType:*** Variant\
***Description:*** An array of column numbers for the rows contained in
the current select set.

**recordids**

***I/O:*** Output ***R/O:*** Required ***DataType:*** Variant\
***Description:*** An array of **GRecordset** object record identifiers
for the data contained in the current select set.

**fieldnames**

***I/O:*** Output ***R/O:*** Required ***DataType:*** Variant\
***Description:*** An array of **GRecordset** object field names for the
data contained in the current select set.

### Remarks
