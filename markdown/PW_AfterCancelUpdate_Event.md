# AfterCancelUpdate Event

### Description

The **AfterCancelUpdate** event allows the implementer of the event
handler to get notification of a **CancelUpdate** event after a
**CancelUpdate** event has been called on the feature or after a
**BeforeCancelUpdate** event has canceled the **CancelUpdate**. The
event handler is passed a Boolean value indicating whether or not the
**CancelUpdate** has been canceled. An **AfterCancelUpdate** event is
raised for each **BeforeCancelUpdate**, regardless of whether or not the
**CancelUpdate** was canceled.

### Syntax

object\_**AfterCancelUpdate(*vbCanceled, objGFeature*)**

### Elements

**object**

Required. The **GFeatureClass** interface.

**vbCanceled**

***I/O***: Input ***R/O***: Required ***DataType***: Boolean\
***Description***: Indicates that **CancelUpdate** was terminated, so it
is necessary to clean up any unprocessed stuff.

**objGFeature**

***I/O***: Input ***R/O***: Required ***DataType***: **GFeature**\
***Description***: The feature instance being updated.

### Remarks

See [Additional Information on GFeatureClass
Events](PW_Events_Info.htm).
