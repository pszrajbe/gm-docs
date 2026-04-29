# AfterLegendEntryChange Event

### Description

The **AfterLegendEntryChange** event is called after a legend entry has
been changed. The event is passed the legend entry object that was
changed, the type of change, and the status of whether or not the change
occurred.

### Syntax

object\_**AfterLegendEntryChange(*objLegendEntry, shChangeType,
bCancel*)**

### Elements

**object**

Required. The **Legend** object.

**objLegendEntry**

***I/O***: Input ***R/O***: Required ***DataType***: LegendEntry\
***Description***:

**shChangeType**

***I/O***: Input ***R/O***: Required ***DataType***: Integer\
***Description***:

**bCancel**

***I/O***: Input ***R/O***: Required ***DataType***: Boolean\
***Description***:

### Remarks

If the *Before* event was called, and it returned a *cancel* value of
True, the corresponding *After* event is not called. If the *Before*
event returned a *cancel* value of False, the corresponding *After*
event is called. If the change to the legend entry fails, all *After*
events are called with a *cancel* value of True.
