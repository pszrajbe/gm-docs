# IsTableSecure Method

### Description

The **IsTableSecure** method returns True if the table in question has
been secured for Long Term Transaction by the GTM Administration
process; otherwise, it returns False.

### Syntax

object.**IsTableSecure(*TableName*)**

### Elements

**object**

Required. The **Transaction** object.

**TableName**

***I/O:*** Input ***R/O:*** Required ***DataType:*** String\
***Description:*** Name of table to test if secured.

### Return Value

***DataType***: Boolean\
***Description:*** True if input table is secured; False if input table
is not secured.

### Remarks
