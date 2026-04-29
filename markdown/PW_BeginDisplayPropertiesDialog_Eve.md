# BeginDisplayPropertiesDialog Event

### Description

The **BeginDisplayPropertiesDialog** event is raised to indicate that
the process of displaying the Properties dialog is about to begin.

### Syntax

object\_**BeginDisplayPropertiesDialog(*Cancel, DialogCancelled*)**

### Elements

**object**

Required. The **CustomPropertiesAdvisor** object

**Cancel**

***I/O:*** Output ***R/O:*** Required ***DataType:*** Boolean\
***Description:*** This value is set to True by the event handler to
indicate to cancel the displaying of the Properties dialog by the
operation.

**DialogCancelled**

***I/O***: Output ***R/O***: Required ***DataType***: Boolean\
***Description:*** If the Cancel argument is True, this value is set by
the event handler to indicate whether or not the Properties dialog was
canceled.

### Return Type

Nothing

### Remarks

The default value of the *Cancel* argument is False, meaning that, by
default, the Properties dialog is displayed by the operation. If the
event handler sets the value of the *Cancel* argument to True, the event
handler then sets the *DialogCancelled* argument to the appropriate
value.
