# BeforeUpdate Event

### Description

The **BeforeUpdate** event allows the implementer of the event handler
to get notification of an **Update** event prior to the **Update** event
being called on the feature. The event handler can stop the **Update**
or can permit it by setting the appropriate return value in the
*vbCanceled* parameter.

### Syntax

object\_**BeforeUpdate(*objGFeature, vbCanceled*)**

### Elements

**object**

Required. The **GFeatureClass** interface.

**objGFeature**

***I/O***: Input ***R/O***: Required ***DataType***: GFeature\
***Description***: The feature instance being updated.

**vbCanceled**

***I/O***: Output ***R/O***: Required ***DataType***: Boolean\
***Description***: Indicates that **Update** will be terminated if set
to True.

### Remarks

See [Additional Information on GFeatureClass
Events](PW_Events_Info.htm).
