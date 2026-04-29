# Size Property

### Description

The **Size** property represents the size of the SQL parameter.

### Syntax

object.**Size**

### Elements

**object**

Required. The **SQLParameter** interface.

### DataType

Read-Write Long

### Remarks

The property is optional. It is only used for character types for which
it is a required property and specifies the number of characters to use
for the parameter. This property becomes read-only after the first
**Execute** is called for the statement.
