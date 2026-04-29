# AfterLegendChange Event

### Description

The **AfterLegendChange** event is called after a legend has been
changed. The event is passed the type of change, and the status of
whether or not the change occurred.

### Syntax

object\_**AfterLegendChange(*shChangeType, bCancel*)**

### Elements

**object**

Required. The **Legend** object.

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
event is called. If the change to the legend fails, all *After* events
are called with a *cancel* value of True.

The possible set of values available for the *ChangeType* parameter are
as follows:

gmlctAll - 1 - Indicates that all properties may have changed.\

gmlctPropertySet - 2 - The contents of the PropertySet object have
changed.\

gmlctName - 3 - The name of the Legend has changed.\

gmlctRefresh - 4 - The legend has been refreshed.
