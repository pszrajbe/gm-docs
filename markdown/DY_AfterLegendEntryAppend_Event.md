# AfterLegendEntryAppend Event

### Description

The **AfterLegendEntryAppend** event is called after a legend entry has
been appended to any underlying legend entries collection. The event is
passed the legend entry object that was appended, and the status of
whether the Append occurred or not.

### Syntax

object\_**AfterLegendEntryAppend(*objLegendEntry, bCancel*)**

### Elements

**object**

Required. The **Legend** object.

**objLegendEntry**

***I/O***: Input ***R/O***: Required ***DataType***: LegendEntry\
***Description***:

**bCancel**

***I/O***: Input ***R/O***: Required ***DataType***: Boolean\
***Description***:

### Remarks

If the *Before* event was called, and it returned a *cancel* value of
True, the corresponding *After* event is not called. If the *Before*
event returned a *cancel* value of False, the corresponding *After*
event is called. If the **Append** method of a legend entries collection
fails, all *After* events are called with a *cancel* value of True.
