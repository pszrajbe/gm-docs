# Delete Method

### Description

The **Delete** method deletes an SQL parameter object from the SQL
parameters collection of the statement.

### Syntax

object.**Delete(*Name*)**

### Elements

**object**

Required. The **SQLParameters** interface.

**Name**

***I/O***: Input ***R/O***: Required ***DataType***: BSTR\
***Description***:

### Remarks

The **Name** is not case sensitive. SQL parameters cannot be deleted
after **Execute** has been called for the statement.
