# BeforeQueryFolderRemove Event

### Description

The **BeforeQueryFolderRemove** event is called before a query folder
has been removed from any underlying query folders collection. The event
is passed the query folder object to be removed, and it returns a value
that indicates whether or not the action should occur.

### Syntax

object\_**BeforeQueryFolderRemove (*objQueryFolder, vbCancel*)**

### Elements

**object**

Required. The root **QueryFolder** object for the GeoWorkspace.

**objQueryFolder**

***I/O***: Input ***R/O***: Required ***DataType***: QueryFolder\
***Description***: The query folder to be removed.  The location in the
QueryFolder hierarchy from which this object will be removed is
available from its Parent and Path properties.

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
