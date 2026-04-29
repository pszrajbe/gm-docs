# AfterAddNew Event

### Description

The **AfterAddNew** event allows the implementer of the event handler to
get notification of an **AddNew** event after an **AddNew** event has
been called on the feature or after a **BeforeAddNew** has canceled the
**AddNew**. The event handler is passed a Boolean value indicating
whether the **AddNew** has been canceled or not. An **AfterAddNew**
event is raised for each **BeforeAddNew**, regardless of whether or not
the **AddNew** was canceled.

### Syntax

object\_**AfterAddNew(*vbCanceled, objGFeature*)**

### Elements

**object**

Required. The **GFeatureClass** interface.

**vbCanceled**

***I/O***: Input ***R/O***: Required ***DataType***: Boolean\
***Description***: Indicates that **AddNew** was terminated, so it is
necessary to clean up any unprocessed stuff.

**objGFeature**

***I/O***: Input ***R/O***: Required ***DataType***: **GFeature**\
***Description***: The feature instance being added.

### Remarks

See [Additional Information on GFeatureClass
Events](PW_Events_Info.htm).
