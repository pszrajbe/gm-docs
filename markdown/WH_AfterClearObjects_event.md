# AfterClearObjects Event

### Description

The **AfterClearObjects** event notifies listeners that the
**Document.SelectedObjects** collection has been cleared and indicates
whether the operation was canceled.

### Syntax

object\_**AfterClearObjects(*vbCancel*)**

### Elements

**object**

Required. The **DocSelectedObjects** object.

**vbCancel**

***I/O***: Input ***R/O***: Required ***DataType***: Boolean\
***Description***: Indicates whether the operation was canceled.
