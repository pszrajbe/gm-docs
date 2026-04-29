# AfterSetValue Event

### Description

The **AfterSetValue** event allows the implementer of the event handler
to get notification of a **SetValue** event after a **SetValue** event
has been called on the attribute or after a **BeforeSetValue** event has
canceled the **SetValue** event. The event handler is passed a Boolean
value indicating whether or not the **SetValue** has been canceled. An
**AfterSetValue** event is raised for each **BeforeSetValue** event,
regardless of whether or not the **SetValue** event was canceled.

### Syntax

object\_**AfterSetValue(*vbCanceled, objGAttribute*)**

### Elements

**object**

Required. The **GAttributeClass** interface.

**vbCanceled**

***I/O***: Input ***R/O***: Required ***DataType***: Boolean\
***Description***: Indicates that **SetValue** was terminated, so it is
necessary to clean up any unprocessed stuff.

**objGAttribute**

***I/O***: Input ***R/O***: Required ***DataType***: **GAttribute**\
***Description***: The attribute being edited.

### Remarks

See [Additional Information on GAttributeClass
Events](PW_Events_Info2.htm).
