# BeforeAddNew Event

### Description

The **BeforeAddNew** event allows the implementer of the event handler
to get notification of an **AddNew** event prior to the **AddNew** event
being called on the feature. The event handler can stop the **AddNew**
event or permit it by setting the appropriate return value in the
*vbCanceled* parameter.

### Syntax

object\_**BeforeAddNew(*vbCanceled*)**

### Elements

**object**

Required. The **GFeatureClass** interface.

**vbCanceled**

***I/O***: Output ***R/O***: Required ***DataType***: Boolean\
***Description***: Indicates that **AddNew** will be terminated if set
to True.

### Remarks

See [Additional Information on GFeatureClass
Events](PW_Events_Info.htm).
