# BeforeCancelUpdate Event

### Description

The **BeforeCancelUpdate** event allows the implementer of the event
handler to get notification of a **CancelUpdate** event prior to the
**CancelUpdate** event\'s being called on the feature. The event handler
can stop the **CancelUpdate** or can permit it by setting the
appropriate return value in the *vbCanceled* parameter.

### Syntax

object\_**BeforeCancelUpdate(*objGFeature, vbCanceled*)**

### Elements

**object**

Required. The **GFeatureClass** interface.

**objGFeature**

***I/O***: Input ***R/O***: Required ***DataType***: **GFeature**\
***Description***: The feature instance being updated.

**vbCanceled**

***I/O***: Output ***R/O***: Required ***DataType***: Boolean\
***Description***: Is used by the caller to determine if the
**CancelUpdate** is being canceled.

### Remarks

See [Additional Information on GFeatureClass
Events](PW_Events_Info.htm).
