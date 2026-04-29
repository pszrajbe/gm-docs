# BeforeDelete Event

### Description

The **BeforeDelete** event allows the implementer of the event handler
to get notification of a **Delete** event prior to the **Delete** event
being called on the feature. The event handler can stop the **Delete**
or can permit it by setting the appropriate return value in the
*vbCanceled* parameter.

### Syntax

object\_**BeforeDelete(*objGFeature, vbCanceled*)**

### Elements

**object**

Required. The **GFeatureClass** interface.

**objGFeature**

***I/O***: Input ***R/O***: Required ***DataType***: **GFeature**\
***Description***: The feature instance being deleted.

**vbCanceled**

***I/O***: Output ***R/O***: Required ***DataType***: Boolean\
***Description***: Indicates that **Delete** will be terminated if set
to True.

### Remarks

See [Additional Information on GFeatureClass
Events](PW_Events_Info.htm).
