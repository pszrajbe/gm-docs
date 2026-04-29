# GetSelectedRows Method

### Description

The **GetSelectedRows** method returns an array of row numbers and an
array of record positions (record identification numbers) corresponding
to a select set of rows. The first item in the array of returned record
identifiers corresponds to the first row number in the array of returned
columns.

### Syntax

object.**GetSelectedRows(*rows, recordids*)**

### Elements

**object**

Required. The **GMDataview** object.

**rows**

***I/O:*** Output ***R/O:*** Required ***DataType:*** Variant\
***Description:*** An array of Data View row numbers for the selected
rows.

**recordids**

***I/O:*** Output ***R/O:*** Required ***DataType:*** Variant\
***Description:*** An array of record identifiers for the rows returned
by the *rows* argument.

### Remarks

When requesting only one set of information (row numbers or record
identifiers), set the other argument to NULL.
