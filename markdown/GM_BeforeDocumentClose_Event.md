# BeforeDocumentClose Event

### Description

The **BeforeDocumentClose** event notifies listeners that the
Application Document (that is, the geoworkspace) is preparing to close.

### Syntax

object\_**BeforeDocumentClose(*cancel*)**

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

This event is fired when the **Document** object receives the
**OnCloseDocument** message.
