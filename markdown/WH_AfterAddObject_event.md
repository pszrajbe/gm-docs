# AfterAddObject Event

### Description

The **AfterAddObject** event notifies listeners that an object has been
added to the **Document.SelectedObjects** collection and indicates
whether the operation was canceled.

### Syntax

object\_**AfterAddObject(*obj, vbCancel*)**

### Elements

**object**

Required. The **DocSelectedObjects** object.

**obj**

***I/O***: Input ***R/O***: Required ***DataType***: Object\
***Description***: The object that was added into the Document's
**DocSelectedObjects** collection.

**vbCancel**

***I/O***: Input ***R/O***: Required ***DataType***: Boolean\
***Description***: Indicates whether the operation was canceled.
