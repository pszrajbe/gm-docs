# BeforeAddObject Event

### Description

The **BeforeAddObject** event notifies listeners that an object will be
added to the **Document.SelectedObjects** collection and allows the
operation to be canceled.

### Syntax

object\_**BeforeAddObject(*obj, pvbCancel*)**

### Elements

**object**

Required. The **DocSelectedObjects** object.

**obj**

***I/O***: Input ***R/O***: Required ***DataType***: Object\
***Description***: The object that will be added into the Document's
**DocSelectedObjects** collection.

**pvbCancel**

***I/O***: Output ***R/O***: Required ***DataType***: Boolean\
***Description***: A return flag that indicates whether the operation
should be canceled.
