# AfterWindowNew Event

### Description

The **AfterWindowNew** event notifies listeners that a new **MapWindow**
or **DataWindow** may have been created.

### Syntax

object\_**AfterWindowNew(*pWindow, vbCanceled*)**

### Elements

**object**

Required. The **Application** object.

**pWindow**

***I/O***: Input ***R/O***: Required ***DataType***: Object\
***Description***: The dispatch pointer to the **MapWindow** or
**DataWindow** object which has just been created. It could be NULL if a
vbCancel was passed out of a **BeforeWindowNew** event.

**vbCanceled**

***I/O***: Input ***R/O***: Required ***DataType***: Boolean\
***Description***: Indicates whether the new operation was cancelled by
any of the **BeforeWindowNew** events so that any unprocessed stuff
needs to be cleaned. If one **BeforeWindowNew** event returned true,
then this value will be true for all **AfterWindowNew** events. If all
**BeforeWindowNew** events returned false, then this parameter will be
false for all **AfterWindowNew** events.

### Return Value

None

### Remarks

If anyone of the **BeforeWindowNew** events returned a true from the
vbCancel parameter, then the only **AfterWindowNew** events that will be
called are those that had the corresponding **BeforeWindowNew** event
called and that returned a vbCancel parameter of false.
