# EndDisplayPropertiesDialog Event

### Description

The **EndDisplayPropertiesDialog** event is raised to indicate that the
process of displaying the Properties dialog has ended. It does not
necessarily mean that the Properties dialog was displayed.

### Syntax

object\_**EndDisplayPropertiesDialog( )**

### Elements

**object**

Required. The **CustomPropertiesAdvisor** object

### Return Type

Nothing

### Remarks

If the value of the advisor's DialogCancelled property is True, the
Properties dialog either was not displayed or it was canceled. If the
value is False, the Properties dialog was displayed, and any edits made
on it were saved.
