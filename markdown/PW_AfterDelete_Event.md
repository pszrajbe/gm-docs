# AfterDelete Event

### Description

The **AfterDelete** event allows the implementer of the event handler to
get notification of a **Delete** event after a **Delete** event has been
called on the feature or after a **BeforeDelete** has canceled the
**Delete**. The event handler is passed a Boolean value indicating
whether or not the **Delete** has been canceled. An **AfterDelete**
event is raised for each **BeforeDelete** event, regardless of whether
or not the **Delete** event was canceled.

### Syntax

object\_**AfterDelete(*vbCanceled, vKeys*)**

### Elements

**object**

Required. The **GFeatureClass** interface.

**vbCanceled**

***I/O***: Input ***R/O***: Required ***DataType***: Boolean\
***Description***: Indicates that **Delete** was terminated, so it is
necessary to clean up any unprocessed stuff.

**vKeys**

***I/O***: Input ***R/O***: Required ***DataType***: Variant\
***Description***: The keys of the feature instance that has already
been deleted.

### Remarks

See [Additional Information on GFeatureClass
Events](PW_Events_Info.htm).
