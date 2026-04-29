# ApplicationExitCanceled Event

### Description

The **ApplicationExitCanceled** event notifies listeners that the
GeoMedia application Exit operation has been canceled. The Application
is still running.

### Syntax

object\_**ApplicationExitCanceled()**

### Elements

**object**

Required. The **Application** object.

### Return Value

None

### Remarks

This event will only be fired if **BeforeApplicationExit\'s** *cancel*
parameter is True.
