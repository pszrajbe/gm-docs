# Path Property

### Description

For the **Application** object, the **Path** property returns the path
of the directory containing the application\'s executable file.

For the **Document** object, the **Path** property returns the path for
the directory containing the document file.

### Syntax

object.**Path**

### Elements

**object**

Required. The **Application** or **Document** object.

### DataType

Read-only String

### Remarks

The **Path** property does not return the file name. Use the
**FullName** property to return the path and filename.
