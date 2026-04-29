# BeforeRemoveObject Event

### Description

The **BeforeRemoveObject** event notifies listeners that an object will
be removed from the **Document.SelectedObjects** collection.

### Syntax

object\_**BeforeRemoveObject(*obj, pvbCancel*)**

### Elements

**object**

Required. The **DocSelectedObjects** object.

**obj**

***I/O***: Input ***R/O***: Required ***DataType***: Object\
***Description***: The object that will be removed from the Document's
**DocSelectedObjects** collection.

**pvbCancel**

***I/O***: Output ***R/O***: Required ***DataType***: Boolean\
***Description***: A return flag that indicates whether the operation
should be canceled.
