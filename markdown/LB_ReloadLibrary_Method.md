# ReloadLibrary Method

### Description

The **ReloadLibrary** method refreshes the in-memory state of the
library with the latest data from the source library database.

### Syntax

object.**ReloadLibrary( )**

### Elements

**object**

Required. The **LibraryConnection** object.

### Remarks

The connection must be open before this method can be called.

If **ReloadLibrary** fails, the library connection remains in a closed
state.
