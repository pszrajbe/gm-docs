# AfterEdit Event

### Description

The **AfterEdit** event allows the implementer of the event handler to
get notification of an **Edit** event after an **Edit** event has been
called on the feature or after a **BeforeEdit** has canceled the
**Edit**. The event handler is passed a Boolean value indicating whether
or not the **Edit** has been canceled. An **AfterEdit** event is raised
for each **BeforeEdit**, regardless of whether or not the **Edit** was
canceled.

### Syntax

object\_**AfterEdit(*vbCanceled, objGFeature*)**

### Elements

**object**

Required. The **GFeatureClass** interface.

**vbCanceled**

***I/O***: Input ***R/O***: Required ***DataType***: Boolean\
***Description***: Indicates that **Edit** was terminated, so it is
necessary to clean up any unprocessed stuff.

**objGFeature**

***I/O***: Input ***R/O***: Required ***DataType***: **GFeature**\
***Description***: The feature instance being edited.

### Remarks

See [Additional Information on GFeatureClass
Events](PW_Events_Info.htm).
