# TargetQueryFolder Property

### Description

The **TargetQueryFolder** property lets you set the **QueryFolder**
object of the target object space.

### Syntax

object.**TargetQueryFolder**

### Elements

**object**

Required. The **LibraryStorageService** object.

### DataType

Read-Write **QueryFolder**

### Remarks

This property is required only when using the **CopyFromLibrary**
method, and is ignored otherwise. If an object copy operation results in
the presence of one or more **Query** objects in its reference tree,
each such **Query** object is added to the target **QueryFolder**
object.
