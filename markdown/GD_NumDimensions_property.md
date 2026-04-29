# NumDimensions Property

### Description

The **NumDimensions** property represents the number of dimensions of
the SQL parameter.

### Syntax

object.**NumDimensions**

### Elements

**object**

Required. The **SQLParameter** interface.

### DataType

Read-Write Long

### Remarks

The property is optional. It is only used for spatial types when the
extension creates new geometry objects in the database. If it is not
specified, the extension will use the default number of dimensions
defined in the database. This property becomes read-only after the first
**Execute** is called for the statement.
