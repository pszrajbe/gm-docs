# VersionUpgrade Event

### Description

The **VersionUpgrade** event notifies listeners that the version of the
object instance in the library needs an upgrade when copying in
overwrite mode. As necessary, the schema of the object table is also
upgraded.

### Syntax

object\_**VersionUpgrade(*vbCancel*)**

### Elements

**object**

Required. The **LibraryStorageService** object.

**vbCancel**

***I/O***: Input/Output ***R/O***: Required ***DataType***:
VARIANT_BOOL\
***Description***: VARIANT_FALSE (the default value) specifies to
upgrade the state of the object instance in the library; VARIANT_TRUE
specifies not to upgrade, and hence the copy workflow fails.

### Remarks
