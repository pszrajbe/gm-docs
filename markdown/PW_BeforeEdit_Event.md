# BeforeEdit Event

### Description

The **BeforeEdit** event allows the implementer of the event handler to
get notification of an **Edit** event prior to the **Edit** event being
called on the feature. The event handler can stop the **Edit** event or
can permit it by setting the appropriate return value in the
*vbCanceled* parameter.

### Syntax

object\_**BeforeEdit(*objGFeature, vbCanceled*)**

### Elements

**object**

Required. The **GFeatureClass** interface.

**objGFeature**

***I/O***: Input ***R/O***: Required ***DataType***: **GFeature**\
***Description***: The feature instance being edited.

**vbCanceled**

***I/O***: Output ***R/O***: Required ***DataType***: Boolean\
***Description***: Indicates that **Edit** will be terminated if set to
True.

### Remarks

See [Additional Information on GFeatureClass
Events](PW_Events_Info.htm).
