# GetSelectedColumns Method

### Description

The **GetSelectedColumns** method returns an array of column numbers and
an array of **GField** objects names corresponding to a select set of
columns. The first item in the returned field name array corresponds to
the first column number in the input columns array. The returned names
are the names of the **GField** objects and not the column names.

### Syntax

object.**GetSelectedColumns(*columns, fieldnames*)**

### Elements

**object**

Required. The **GMDataview** object.

**columns**

***I/O:*** Output ***R/O:*** Required ***DataType:*** Variant\
***Description:*** An array of column numbers for the selected columns.

**fieldnames**

***I/O:*** Output ***R/O:*** Required ***DataType:*** Variant\
***Description:*** An array of **GField** object names for the columns
returned by the *columns* argument.

### Remarks

When requesting only one set of information (column numbers or record
identifiers), set the other argument to NULL.
