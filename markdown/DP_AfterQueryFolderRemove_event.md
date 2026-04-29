# AfterQueryFolderRemove Event

### Description

The **AfterQueryFolderRemove** event is called after a query folder has
been removed from any underlying query folders collection. The event is
passed the query folder object that was removed, and the status of
whether the Remove occurred or not.

### Syntax

object\_**AfterQueryFolderRemove (*objQueryFolder, vbCanceled*)**

### Elements

**object**

Required. The root **QueryFolder** object for the GeoWorkspace.

**objQueryFolder**

***I/O***: Input ***R/O***: Required ***DataType***: QueryFolder\
***Description***: The query folder that was removed.

**vbCanceled**

***I/O***: Input ***R/O***: Required ***DataType***: Boolean\
***Description***: Value that indicates whether the remove occurred or
not.

### Remarks

If the *Before* event was called, and it returned a *cancel* value of
True, the corresponding *After* event is not called. If the *Before*
event returned a *cancel* value of False, the corresponding *After*
event is called. If the **Remove** method of a query folders collection
fails, all *After* events are called with a *canceled* value of True.
