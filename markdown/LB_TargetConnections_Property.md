# TargetConnections Property

### Description

The **TargetConnections** property lets you set the **Connections**
collection object of the target object space.

### Syntax

object.**TargetConnections**

### Elements

**object**

Required. The **LibraryStorageService** object.

### DataType

Read-Write **Connections**

### Remarks

This property is required when using the **CopyFromLibrary** method, and
ignored otherwise. It is used to perform Connection fix-ups. This object
is the **Connections** object of the active GeoWorkspace when copying
objects from a Library in the desktop products.
