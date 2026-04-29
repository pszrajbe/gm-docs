# BeforeQueryFolderChange Event

### Description

The **BeforeQueryFolderChange** event is called before a query folder
has been changed. The event is passed the query folder object that will
be changed and the type of change and the new value it will be changed
to, and it returns a value that indicates whether or not the action
should occur.

### Syntax

object\_ **BeforeQueryFolderChange (*objQueryFolder, shChangeType,
vNewValue, vbCancel*)**

### Elements

**object**

Required. The root **QueryFolder** object for the GeoWorkspace.

**objQueryFolder**

***I/O***: Input ***R/O***: Required ***DataType***: QueryFolder\
***Description***: The query folder that will be changed.  The location
in the QueryFolder hierarchy of this object being changed is available
from its Parent and Path properties.

**shChangeType**

***I/O***: Input ***R/O***: Required ***DataType***: Integer\
***Description***: The change type: 1 - Name, 2 - Description

**vNewValue**

***I/O***: Input ***R/O***: Required ***DataType***: Variant\
***Description***: The new value of the change type for the query
folder.

**vbCancel**

***I/O***: Output ***R/O***: Required ***DataType***: Boolean\
***Description***: Value that indicates whether or not the action should
occur.

### Remarks

If the *cancel* argument is True, cleanup of the event must occur in the
*Before* event. The corresponding *After* event is not called. In
addition, all subsequent *Before* events are not called. The *Before*
events that were called before the *Before* event that returned a
*cancel* of True have their *After* events called with the *canceled*
arguments set to True.

The possible set of values available for the sh*ChangeType* parameter
indicate the following:

[·]{style="font-family:Symbol"}  gmqfctName: 1 - The name of the query
folder changing/changed.

[·]{style="font-family:Symbol"}  gmqfctDescription: 2 - The description
of the query folder changing/changed.
