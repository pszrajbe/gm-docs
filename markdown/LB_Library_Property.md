# Library Property

### Description

The **Library** property returns the associated **Library** object.

### Syntax

object.**Library**

### Elements

**object**

Required. The **LibraryConnection** object.

### DataType

Read-Only Object

### Remarks

The **Library** object contains generic object folders which in turn
contain objects that are placeholders (monikers) for the discoverable
objects in the library. This supports the required browsing capability
and protects the discoverable objects from unwanted references from the
active workspace. This property returns a NULL value if the connection
is in closed state or if a call open to the library fails.
