# MapView Property

### Description

The **MapView** property points to a **GMMapView** object. The
**GMDigitizingTabletInterface** object sends position information to the
**GMMapView**.**BroadcastWorldPoint** method.

### Syntax

object.**MapView**

### Elements

**object**

Required. The **GMDigitizingTabletInterface** object.

### DataType

Read-Write Object

### Remarks

The property's default value is NULL. If NULL, no position information
is sent from the **GMMapView.BroadcastWorldPoint** method; however, the
**GMDigitizingTabletInterface** object still fire its events.
