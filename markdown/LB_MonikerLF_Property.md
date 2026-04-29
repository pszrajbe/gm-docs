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

Required. The **LibraryFolder** object.

### DataType

Read-Only String

### Remarks

Client components can make use of the **LibraryStorageService** object
to bind to an object instance using this moniker string.

However, the moniker string value will remain empty for the flat library
folder objects (i.e., **LibraryFolder** for which the
**LibrarySubFolders** property returns Null) and can be used only on
those objects that are hierarchical (for example, **LegendEntry**,
**QueryFolder**, and **StyleFolder**).
