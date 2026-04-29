# Connect Method

### Description

The **Connect** method opens a Library object space and populates the
**Library** object. Once the Library is connected successfully, the
active workspace object can browse all of the discoverable objects that
are available in the Library object space.

### Syntax

object.**Connect(*creation_flag, objCSSMgr*)**

### Elements

**object**

Required. The **LibraryConnection** object.

**creation_flag**

***I/O***: Input ***R/O***: Optional ***DataType***: VARIANT_BOOL\
***Description***: Creates a new **Library** object if none exists. By
default, this flag is False, which indicates that this call attempts to
load an existing **Library** object.

**objCSSMgr**

***I/O***: Input ***R/O***: Optional ***DataType***: CoordSystemsMgr\*\
***Description***: Specifies the CSS Mgr object to be used for the new
library object space. This parameter is required if the *creation_flag*
is True.

### Remarks

The **Connect** method creates library object space only if one does not
exist in the underlying database. If a library object space already
exists, this method ignores *creation_flag* and connects to the existing
library object space.

This method raises an appropriate exception if an attempt has been made
to open a library connection which is already opened in the current
session.

If the connect operation fails, the **LibraryConnection** will be in
closed state.
