# BeforeLegendChange Event

### Description

The **BeforeLegendChange** event is called before a legend has been
changed. The event is passed the type of change, and it returns a value
that indicates whether or not the action should occur.

### Syntax

object\_**BeforeLegendChange (*shChangeType, bCancel*)**

### Elements

**object**

Required. The **Legend** object.

**shChangeType**

***I/O***: Input ***R/O***: Required ***DataType***: Integer\
***Description***:

**bCancel**

***I/O***: Output ***R/O***: Required ***DataType***: Boolean\
***Description***:

### Remarks

If the *bCancel* argument is True, cleanup of the event must occur in
the *Before* event. The corresponding *After* event is not called. In
addition, all subsequent *Before* events are not called. The *Before*
events that were called before the *Before* event that returned a
*cancel* of True have their *After* events called with the *cancel*
arguments set to True.

The possible set of values available for the *ChangeType* parameter are
as follows:

- *gmlctAll* -- 1 -- All properties may have changed.
- *gmlctPropertySet* -- 2 -- The contents of the PropertySet object have
  changed.
- *gmlctName* -- 3 -- The name of the Legend has changed.
- *gmlctRefresh* -- 4 -- The Refresh method has been called.
