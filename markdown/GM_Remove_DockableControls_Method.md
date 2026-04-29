# Remove (DockableControls) Method

### Description

The **Remove** method removes the specified **DockableControl** object
from the collection. The ordinal position of the object or the dispatch
pointer (or ProgID) of the ActiveX control for which the dockable window
wraps is a required input for this method to identify the object to
remove.

### Syntax

object.**Remove(vIndex)**

### Elements

**object**

Required. The **DockableControls** object.

**vIndex**

***I/O***: Input ***R/O***: Required ***DataType***: Long, String, or
Dispatch pointer\
***Description***: The ordinal position, ProgID, or the dispatch pointer
of the object to remove.

### Remarks
