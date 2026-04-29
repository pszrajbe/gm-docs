# AfterUpdate Event

### Description

The **AfterUpdate** event allows the implementer of the event handler to
get notification of an **Update** event after an **Update** event has
been called on the feature or after a **BeforeUpdate** event has
canceled the **Update**. The event handler is passed a Boolean value
indicating whether or not the **Update** has been canceled. An
**AfterUpdate** event is raised for each **BeforeUpdate**, regardless of
whether or not the **Update** was canceled.

### Syntax

object\_**AfterUpdate(*vbCanceled, objGFeature*)**

### Elements

**object**

Required. The **GFeatureClass** interface.

**vbCanceled**

***I/O***: Input ***R/O***: Required ***DataType***: Boolean\
***Description***: Indicates that **Update** was terminated, so it is
necessary to clean up any unprocessed stuff.

**objGFeature**

***I/O***: Input ***R/O***: Required ***DataType***: **GFeature**\
***Description***: The feature instance being updated.

### Remarks

See [Additional Information on GFeatureClass
Events](PW_Events_Info.htm).
