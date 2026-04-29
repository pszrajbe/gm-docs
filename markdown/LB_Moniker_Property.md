# Moniker Property

### Description

The **Moniker** property returns the
[RemoteReferenceMoniker](LB_RemoteReferenceMoniker.htm) string, which
can uniquely identify an object instance in the underlying library
database.

### Syntax

object.**Moniker**

### Elements

**object**

Required. The **LibraryMember** object.

### DataType

Read-only String

### Remarks

Client components can make use of the **LibraryStorageService** object
to bind to an object instance using this moniker string.
