# Name Property

### Description

The **Name** property represents the name of the SQL parameter.

### Syntax

object.**Name**

### Elements

**object**

Required. The **SQLParameter** interface.

### DataType

Read-Write String

### Remarks

The property is required and must match the name used for the parameter
in the SQL string. The Name is not case sensitive and does not include
the required \' : \' character in the PL/SQL block. This property
becomes read-only after the first **Execute** has been called for the
statement.
