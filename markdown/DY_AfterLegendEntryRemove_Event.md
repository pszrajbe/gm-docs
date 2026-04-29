# AfterLegendEntryRemove Event

### Description

The **AfterLegendEntryRemove** event is called after a legend entry has
been removed from any underlying legend entries collection. The event is
passed the legend entry object that was removed, the legend entries
collection from which it was removed, the location in the previous
collection from which it was removed, and the status of whether the
Remove occurred or not.

### Syntax

object\_**AfterLegendEntryRemove (*objLegendEntry, objLegendEntries,
lIndex, bCancel*)**

### Elements

**object**

Required. The **Legend** object.

**objLegendEntry**

***I/O***: Input ***R/O***: Required ***DataType***: LegendEntry\
***Description***:

**objLegendEntries**

***I/O***: Input ***R/O***: Required ***DataType***: LegendEntries\
***Description***:

**lIndex**

***I/O***: Input ***R/O***: Required ***DataType***: Long\
***Description***:

**bCancel**

***I/O***: Input ***R/O***: Required ***DataType***: Boolean\
***Description***:

### Remarks

If the *Before* event was called, and it returned a *cancel* value of
True, the corresponding *After* event is not called. If the *Before*
event returned a *cancel* value of False, the corresponding *After*
event is called. If the **Remove** method of a legend entries collection
fails, all *After* events are called with a *cancel* value of True.
