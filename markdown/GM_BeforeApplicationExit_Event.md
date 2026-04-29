# BeforeApplicationExit Event

### Description

The **BeforeApplicationExit** event notifies listeners that the GeoMedia
application is preparing to exit.

### Syntax

object\_**BeforeApplicationExit(*cancel*)**

### Elements

**object**

Required. The **Application** object.

**cancel**

***I/O***: Output ***R/O***: Required ***DataType***: Boolean\
***Description***: Indicates whether or not this operation should be
terminated. A value of True indicates that the event handler wishes to
stop this operation. A value of False indicates that the operation
should be continued.

### Return Value

None

### Remarks

This event is not being raised from the Application object, as one would
expect, but is coming from the CMainFrame::OnClose method. This is
because the mainframe terminates the commands before it tells the
application to exit. This event must be fired to the commands before
they are terminated.
