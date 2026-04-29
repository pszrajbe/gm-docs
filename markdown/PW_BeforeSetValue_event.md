# BeforeSetValue Event

### Description

The **BeforeSetValue** event event allows the implementer of the event
handler to get notification of a **SetValue** event prior to the
**SetValue** event being called on the attribute. The event handler can
stop the **SetValue** or can permit it by setting the appropriate return
value in the *vbCanceled* parameter.

### Syntax

object\_**BeforeSetValue(*objGAttribute, nNewValue, vbCanceled*)**

### Elements

**object**

Required. The **GAttributeClass** interface.

**objGAttribute**

***I/O***: Input ***R/O***: Required ***DataType***: **GAttribute**\
***Description***: The attribute being edited.

**nNewValue**

***I/O***: Input ***R/O***: Required ***DataType***: Variant\
***Description***: The value to be assigned to the property.

**vbCanceled**

***I/O***: Output ***R/O***: Required ***DataType***: Boolean\
***Description***: Indicates that **SetValue** will be terminated if set
to True.

### Remarks

See [Additional Information on GAttributeClass
Events](PW_Events_Info2.htm).
