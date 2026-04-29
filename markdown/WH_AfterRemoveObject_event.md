# AfterRemoveObject Event

### Description

The **AfterRemoveObject** event notifies listeners that an object has
been removed from the **Document.SelectedObjects** collection and
indicates whether the operation was canceled.

### Syntax

object\_**AfterRemoveObject(*obj, vbCancel*)**

### Elements

**object**

Required. The **DocSelectedObjects** object.

**obj**

***I/O***: Input ***R/O***: Required ***DataType***: Object\
***Description***: The object that was removed from the Document's
**DocSelectedObjects** collection.

**vbCancel**

***I/O***: Input ***R/O***: Required ***DataType***: Boolean\
***Description***: Indicates whether the operation was canceled.
