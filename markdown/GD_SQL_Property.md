# SQL Property

### Description

The **SQL** property specifies the SQL string for the statement.

### Syntax

object.**SQL**

### Elements

**object**

Required. The **ExecuteSQL** interface.

### DataType

Read-Write String

### Remarks

Required. This string is the SQL that the statement will execute. The
SQL can either be any non-select SQL statement to be executed in the
database, or in the form of an anonymous PL/SQL block with parameters.
The client must wrap a PL/SQL block with \"begin\" and \"end\", and
include any parameters that will be used, prefixed with a \':\'. This
property is updateable until a call to **Execute** is made. An error is
returned if this property is set after **Execute** is called.
