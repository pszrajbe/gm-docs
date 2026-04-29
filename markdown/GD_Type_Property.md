# Type Property

### Description

The **Type** property represents the type of the SQL parameter.

### Syntax

object.**Type**

### Elements

**object**

Required. The **SQLParameter** interface.

### DataType

Read-Write Short

### Remarks

The property is required. This property becomes read-only after the
first **Execute** has been called for the statement.

Refer to the [CreateSQLParameter](GD_CreateSQLParameter_Method.htm)
method for a list of supported SQL parameter types.
