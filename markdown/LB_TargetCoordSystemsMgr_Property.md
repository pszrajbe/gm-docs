# TargetCoordSystemsMgr Property

### Description

The **TargetCoordSystemsMgr** property lets you specify the
**CoordSystemsMgr** object of the target object space.

### Syntax

object.**TargetCoordSystemsMgr**

### Elements

**object**

Required. The **LibraryStorageService** object.

### DataType

Read-Write **CoordSystemsMgr**

### Remarks

This property is required when using the **CopyFromLibrary** method, and
ignored otherwise. It is used to perform coordinate system fix-ups. This
object is the **CoordSystemsMgr** object of the active GeoWorkspace when
copying objects from a Library in the desktop products.
