# Append Method

### Description

The **Append** method appends a SQL parameter object to the SQL
parameters collection of the statement.

### Syntax

object.**Append(*pSQLParameter*)**

### Elements

**object**

Required. The **SQLParameters** interface.

**pSQLParameter**

***I/O***: Input ***R/O***: Required ***DataType***: SQLParameter\*\
***Description***:

### Remarks

The SQL parameters collection must contain an SQL parameter object for
each parameter specified in the SQL string. SQL parameters cannot be
appended after **Execute** has been called for the statement.
