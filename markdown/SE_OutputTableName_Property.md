# OutputTableName Property

### Description

The **OutputTableName** property specifies the name of the database
table to which the input recordset will be output.

### Syntax

object.**OutputTableName**

### Elements

**object**

Required. The **OutputToTableService** object.

### DataType

Read/write String

### Remarks

This table name is used to create a new table. In the case of a data
server which alters the name, the actual new table name is reflected
immediately when the value is retrieved.
